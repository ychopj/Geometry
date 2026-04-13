# NLU模块详细设计 - 自然语言到约束的AI转换

## 📋 模块概述

**职责**: 将人类自然语言转换为结构化的几何意图和约束条件

**输入**: 自然语言文本 (中文/英文)
**输出**: 结构化JSON (实体、参数、约束、关系)

---

## 🏗️ 一、模块架构

### 1.1 四层处理流程

```
自然语言输入
     ↓
[1. 意图识别层] → 确定操作类型 (CREATE/MODIFY/QUERY)
     ↓
[2. 实体提取层] → 识别几何体、参数、数值
     ↓
[3. 关系解析层] → 提取约束关系、空间关系
     ↓
[4. 歧义消解层] → 处理指代、推断隐含信息
     ↓
结构化输出
```

### 1.2 完整实现

```python
# nlu_module.py

from typing import Dict, List, Any
from dataclasses import dataclass
import torch
from transformers import AutoTokenizer, AutoModel
import re
import json

@dataclass
class Entity:
    """实体类"""
    name: str                    # 实体名称 (如 cylinder_1)
    type: str                    # 几何类型 (cylinder, box, pipe...)
    parameters: Dict[str, Any]   # 参数字典
    position: tuple = None       # 文本中的位置

@dataclass
class Constraint:
    """约束类"""
    type: str                    # 约束类型 (ratio, bound, spatial...)
    entities: List[str]          # 涉及的实体
    expression: str              # 约束表达式
    parameters: Dict[str, Any]   # 约束参数

@dataclass
class StructuredIntent:
    """结构化意图输出"""
    intent_type: str             # CREATE/MODIFY/QUERY
    entities: List[Entity]
    constraints: List[Constraint]
    objectives: List[Dict]       # 优化目标
    spatial_relations: List[Dict]  # 空间关系


class NLUModule:
    """自然语言理解模块主类"""

    def __init__(self, model_name="THUDM/chatglm3-6b"):
        # 加载基础模型
        self.tokenizer = AutoTokenizer.from_pretrained(model_name, trust_remote_code=True)
        self.base_model = AutoModel.from_pretrained(model_name, trust_remote_code=True).half().cuda()

        # 子模块
        self.intent_classifier = IntentClassifier()
        self.entity_extractor = EntityExtractor()
        self.relation_parser = RelationParser()
        self.ambiguity_resolver = AmbiguityResolver()

        # 加载知识库
        self.geometry_ontology = self._load_geometry_ontology()
        self.constraint_patterns = self._load_constraint_patterns()

    def process(self, text: str, context: Dict = None) -> StructuredIntent:
        """主处理流程"""

        # Step 1: 意图分类
        intent_type = self.intent_classifier.classify(text)

        # Step 2: 实体提取
        entities = self.entity_extractor.extract(text, self.geometry_ontology)

        # Step 3: 关系解析
        constraints = self.relation_parser.parse_constraints(text, entities)
        spatial_relations = self.relation_parser.parse_spatial_relations(text, entities)

        # Step 4: 目标提取
        objectives = self._extract_objectives(text, entities)

        # Step 5: 歧义消解
        resolved = self.ambiguity_resolver.resolve(
            entities, constraints, spatial_relations, context
        )

        return StructuredIntent(
            intent_type=intent_type,
            entities=resolved['entities'],
            constraints=resolved['constraints'],
            objectives=objectives,
            spatial_relations=resolved['spatial_relations']
        )


# ========================================
# 一、意图分类器
# ========================================

class IntentClassifier:
    """意图分类: CREATE/MODIFY/QUERY"""

    INTENT_KEYWORDS = {
        'CREATE': ['创建', '建立', '生成', '设计', '制作', 'create', 'make', 'design'],
        'MODIFY': ['修改', '调整', '改变', '更新', 'modify', 'change', 'adjust'],
        'QUERY': ['查询', '显示', '查看', '什么', 'show', 'query', 'what'],
        'DELETE': ['删除', '移除', '去掉', 'delete', 'remove']
    }

    def classify(self, text: str) -> str:
        """基于关键词的快速分类"""
        text_lower = text.lower()

        scores = {}
        for intent, keywords in self.INTENT_KEYWORDS.items():
            score = sum(1 for kw in keywords if kw in text_lower)
            scores[intent] = score

        return max(scores, key=scores.get) if max(scores.values()) > 0 else 'CREATE'


# ========================================
# 二、实体提取器
# ========================================

class EntityExtractor:
    """提取几何实体和参数"""

    # 几何体类型识别
    GEOMETRY_TYPES = {
        'cylinder': ['圆柱', '圆柱体', 'cylinder'],
        'box': ['立方体', '长方体', '盒子', 'box', 'cube'],
        'sphere': ['球', '球体', 'sphere'],
        'cone': ['圆锥', '锥体', 'cone'],
        'pipe': ['管道', '管子', 'pipe', 'tube'],
        'plate': ['板', '平板', 'plate'],
        'beam': ['梁', '横梁', 'beam']
    }

    # 参数识别模式
    PARAMETER_PATTERNS = {
        'radius': r'半径\s*[:=]?\s*([0-9.]+)\s*(cm|mm|m)?',
        'diameter': r'直径\s*[:=]?\s*([0-9.]+)\s*(cm|mm|m)?',
        'height': r'高度?\s*[:=]?\s*([0-9.]+)\s*(cm|mm|m)?',
        'length': r'长度?\s*[:=]?\s*([0-9.]+)\s*(cm|mm|m)?',
        'width': r'宽度?\s*[:=]?\s*([0-9.]+)\s*(cm|mm|m)?',
        'thickness': r'厚度\s*[:=]?\s*([0-9.]+)\s*(cm|mm|m)?',
    }

    def extract(self, text: str, ontology: Dict) -> List[Entity]:
        """提取所有实体"""
        entities = []

        # 1. 识别几何体类型
        geometry_mentions = self._find_geometries(text)

        # 2. 为每个几何体提取参数
        for idx, (geo_type, mention_pos) in enumerate(geometry_mentions):
            entity_name = f"{geo_type}_{idx+1}"

            # 提取该几何体的参数
            parameters = self._extract_parameters(text, geo_type, mention_pos)

            entities.append(Entity(
                name=entity_name,
                type=geo_type,
                parameters=parameters,
                position=mention_pos
            ))

        return entities

    def _find_geometries(self, text: str) -> List[tuple]:
        """查找文本中的几何体提及"""
        found = []

        for geo_type, keywords in self.GEOMETRY_TYPES.items():
            for keyword in keywords:
                for match in re.finditer(re.escape(keyword), text):
                    found.append((geo_type, match.span()))

        # 按出现顺序排序
        found.sort(key=lambda x: x[1][0])
        return found

    def _extract_parameters(self, text: str, geo_type: str, mention_pos: tuple) -> Dict:
        """提取参数值"""
        parameters = {}

        # 搜索窗口: 几何体提及前后50个字符
        start = max(0, mention_pos[0] - 50)
        end = min(len(text), mention_pos[1] + 100)
        context = text[start:end]

        # 应用正则模式
        for param_name, pattern in self.PARAMETER_PATTERNS.items():
            match = re.search(pattern, context)
            if match:
                value = float(match.group(1))
                unit = match.group(2) if match.lastindex >= 2 else 'mm'

                parameters[param_name] = {
                    'value': value,
                    'unit': unit
                }

        return parameters


# ========================================
# 三、关系解析器
# ========================================

class RelationParser:
    """解析约束关系和空间关系"""

    # 约束关系模式
    CONSTRAINT_PATTERNS = [
        # 比例关系: "A是B的N倍"
        {
            'pattern': r'(\w+)是(\w+)的\s*([0-9.]+)\s*倍',
            'type': 'ratio',
            'extractor': lambda m: {
                'left': m.group(1),
                'right': m.group(2),
                'ratio': float(m.group(3))
            }
        },

        # 等式关系: "A等于B"
        {
            'pattern': r'(\w+)等于(\w+)',
            'type': 'equality',
            'extractor': lambda m: {
                'left': m.group(1),
                'right': m.group(2)
            }
        },

        # 上界约束: "体积不超过1000"
        {
            'pattern': r'(\w+)不超过\s*([0-9.]+)',
            'type': 'upper_bound',
            'extractor': lambda m: {
                'parameter': m.group(1),
                'value': float(m.group(2))
            }
        },

        # 下界约束: "距离至少5米"
        {
            'pattern': r'(\w+)至少\s*([0-9.]+)\s*(cm|mm|m)?',
            'type': 'lower_bound',
            'extractor': lambda m: {
                'parameter': m.group(1),
                'value': float(m.group(2)),
                'unit': m.group(3) or 'mm'
            }
        },

        # 范围约束: "温度在20到30度之间"
        {
            'pattern': r'(\w+)在\s*([0-9.]+)\s*到\s*([0-9.]+)',
            'type': 'range',
            'extractor': lambda m: {
                'parameter': m.group(1),
                'min': float(m.group(2)),
                'max': float(m.group(3))
            }
        }
    ]

    # 空间关系模式
    SPATIAL_PATTERNS = {
        'distance': r'(\w+)和(\w+)之间?距离\s*([>=<]+)?\s*([0-9.]+)',
        'parallel': r'(\w+)平行于(\w+)',
        'perpendicular': r'(\w+)垂直于(\w+)',
        'align': r'(\w+)对齐(\w+)',
        'above': r'(\w+)在(\w+)上方',
        'below': r'(\w+)在(\w+)下方',
        'left': r'(\w+)在(\w+)左侧',
        'right': r'(\w+)在(\w+)右侧',
    }

    def parse_constraints(self, text: str, entities: List[Entity]) -> List[Constraint]:
        """解析约束条件"""
        constraints = []

        for pattern_def in self.CONSTRAINT_PATTERNS:
            for match in re.finditer(pattern_def['pattern'], text):
                params = pattern_def['extractor'](match)

                # 映射到实际实体
                mapped_params = self._map_to_entities(params, entities)

                constraints.append(Constraint(
                    type=pattern_def['type'],
                    entities=self._get_involved_entities(mapped_params),
                    expression=match.group(0),
                    parameters=mapped_params
                ))

        return constraints

    def parse_spatial_relations(self, text: str, entities: List[Entity]) -> List[Dict]:
        """解析空间关系"""
        relations = []

        for relation_type, pattern in self.SPATIAL_PATTERNS.items():
            for match in re.finditer(pattern, text):
                relations.append({
                    'type': relation_type,
                    'objects': [match.group(1), match.group(2)],
                    'details': match.groups()[2:] if match.lastindex > 2 else None
                })

        return relations

    def _map_to_entities(self, params: Dict, entities: List[Entity]) -> Dict:
        """将文本参数映射到实体"""
        # 简化版: 基于名称匹配
        mapping = {
            '高度': 'height',
            '直径': 'diameter',
            '半径': 'radius',
            '长度': 'length',
            '宽度': 'width',
            '体积': 'volume',
            '距离': 'distance'
        }

        mapped = {}
        for key, value in params.items():
            if key in mapping:
                mapped[mapping[key]] = value
            else:
                mapped[key] = value

        return mapped


# ========================================
# 四、歧义消解器
# ========================================

class AmbiguityResolver:
    """消解歧义和指代"""

    def resolve(self, entities, constraints, spatial_relations, context=None):
        """主消解流程"""

        # 1. 指代消解
        resolved_entities = self._resolve_coreference(entities)

        # 2. 约束归属消解
        resolved_constraints = self._resolve_constraint_attachment(
            resolved_entities, constraints
        )

        # 3. 隐含信息推断
        inferred = self._infer_implicit_info(
            resolved_entities, resolved_constraints
        )

        return {
            'entities': inferred['entities'],
            'constraints': inferred['constraints'],
            'spatial_relations': spatial_relations
        }

    def _resolve_coreference(self, entities: List[Entity]) -> List[Entity]:
        """指代消解: A, B, 它"""
        # 构建别名映射
        entity_map = {}

        for entity in entities:
            # 如果文本中有"A", "B"等标记
            if hasattr(entity, 'alias'):
                entity_map[entity.alias] = entity.name

        return entities

    def _resolve_constraint_attachment(self, entities, constraints):
        """确定约束作用于哪个实体"""

        for constraint in constraints:
            # 基于距离的启发式
            if not constraint.entities:
                # 找到最近提及的实体
                nearest_entity = self._find_nearest_entity(
                    constraint, entities
                )
                constraint.entities = [nearest_entity.name]

        return constraints

    def _infer_implicit_info(self, entities, constraints):
        """推断隐含信息"""

        # 例如: 如果提到"圆柱直径10cm"但没说半径,自动推导半径=5cm
        for entity in entities:
            if entity.type == 'cylinder':
                if 'diameter' in entity.parameters and 'radius' not in entity.parameters:
                    entity.parameters['radius'] = {
                        'value': entity.parameters['diameter']['value'] / 2,
                        'unit': entity.parameters['diameter']['unit']
                    }

        return {'entities': entities, 'constraints': constraints}


# ========================================
# 五、知识库加载
# ========================================

class GeometryOntology:
    """几何本体知识库"""

    ONTOLOGY = {
        'cylinder': {
            'required_params': ['radius', 'height'],
            'optional_params': ['diameter'],
            'formulas': {
                'volume': 'PI * radius^2 * height',
                'surface_area': '2*PI*radius*height + 2*PI*radius^2',
                'diameter': '2 * radius'
            },
            'constraints': {
                'radius > 0',
                'height > 0'
            }
        },

        'box': {
            'required_params': ['length', 'width', 'height'],
            'formulas': {
                'volume': 'length * width * height',
                'surface_area': '2*(length*width + width*height + height*length)'
            }
        },

        'sphere': {
            'required_params': ['radius'],
            'formulas': {
                'volume': '(4/3) * PI * radius^3',
                'surface_area': '4 * PI * radius^2'
            }
        }
    }

    @classmethod
    def get_params(cls, geometry_type: str):
        return cls.ONTOLOGY.get(geometry_type, {})


# ========================================
# 六、高级: 基于LLM的Few-Shot提取
# ========================================

class LLMEnhancedExtractor:
    """使用大语言模型增强提取能力"""

    FEW_SHOT_PROMPT = """
你是3D几何造型专家。从用户描述中提取结构化信息。

# 示例1
输入: "创建一个圆柱体,高度20cm,直径10cm"
输出:
{
  "intent": "CREATE",
  "entities": [
    {
      "type": "cylinder",
      "parameters": {
        "height": {"value": 20, "unit": "cm"},
        "diameter": {"value": 10, "unit": "cm"}
      }
    }
  ],
  "constraints": []
}

# 示例2
输入: "圆柱A的高度是直径的2倍,体积不超过1000立方厘米"
输出:
{
  "intent": "CREATE",
  "entities": [
    {
      "name": "A",
      "type": "cylinder"
    }
  ],
  "constraints": [
    {
      "type": "ratio",
      "expression": "height = 2 * diameter"
    },
    {
      "type": "upper_bound",
      "parameter": "volume",
      "value": 1000,
      "unit": "cm^3"
    }
  ]
}

# 现在处理
输入: {user_input}
输出:
"""

    def __init__(self, model):
        self.model = model

    def extract(self, text: str) -> Dict:
        """使用LLM提取"""
        prompt = self.FEW_SHOT_PROMPT.format(user_input=text)

        response = self.model.chat(prompt)

        # 解析JSON
        try:
            return json.loads(response)
        except:
            # 降级到规则方法
            return None


# ========================================
# 七、测试用例
# ========================================

if __name__ == "__main__":
    # 初始化
    nlu = NLUModule()

    # 测试用例1: 简单几何体
    result1 = nlu.process("创建一个圆柱体,半径5cm,高度10cm")
    print("=== 测试1 ===")
    print(json.dumps(result1.__dict__, indent=2, ensure_ascii=False))

    # 测试用例2: 带约束
    result2 = nlu.process("圆柱高度是直径的3倍,体积不超过1000立方厘米")
    print("\n=== 测试2 ===")
    print(json.dumps(result2.__dict__, indent=2, ensure_ascii=False))

    # 测试用例3: 多实体
    result3 = nlu.process("""
        创建两个圆柱A和B:
        - A的高度20cm,直径10cm
        - B的直径是A的1.5倍
        - A和B之间距离至少5cm
    """)
    print("\n=== 测试3 ===")
    print(json.dumps(result3.__dict__, indent=2, ensure_ascii=False))
```

---

## 🎯 二、训练数据设计

### 2.1 标注数据格式

```json
{
  "id": "train_001",
  "text": "创建一个圆柱体,高度是直径的2倍,体积1000立方厘米",
  "annotation": {
    "intent": "CREATE",
    "entities": [
      {
        "text": "圆柱体",
        "type": "GEOMETRY",
        "label": "cylinder",
        "span": [4, 7]
      },
      {
        "text": "高度",
        "type": "PARAMETER",
        "label": "height",
        "span": [8, 10]
      },
      {
        "text": "直径",
        "type": "PARAMETER",
        "label": "diameter",
        "span": [12, 14]
      },
      {
        "text": "2倍",
        "type": "RATIO",
        "value": 2,
        "span": [15, 17]
      },
      {
        "text": "体积",
        "type": "PARAMETER",
        "label": "volume",
        "span": [18, 20]
      },
      {
        "text": "1000",
        "type": "VALUE",
        "value": 1000,
        "span": [20, 24]
      },
      {
        "text": "立方厘米",
        "type": "UNIT",
        "value": "cm^3",
        "span": [24, 28]
      }
    ],
    "relations": [
      {
        "type": "RATIO_CONSTRAINT",
        "head": "height",
        "tail": "diameter",
        "ratio": 2
      },
      {
        "type": "UPPER_BOUND",
        "parameter": "volume",
        "value": 1000,
        "unit": "cm^3"
      }
    ]
  }
}
```

### 2.2 数据增强策略

```python
class DataAugmentation:
    """训练数据增强"""

    @staticmethod
    def synonym_replacement(text: str, synonym_dict: Dict) -> str:
        """同义词替换"""
        # "创建" → "生成", "制作", "建立"
        for word, synonyms in synonym_dict.items():
            if word in text:
                text = text.replace(word, random.choice(synonyms))
        return text

    @staticmethod
    def parameter_variation(annotation: Dict) -> Dict:
        """参数值变化"""
        # 保持结构,改变数值
        new_annotation = copy.deepcopy(annotation)
        for entity in new_annotation['entities']:
            if entity['type'] == 'VALUE':
                entity['value'] *= random.uniform(0.5, 2.0)
        return new_annotation

    @staticmethod
    def back_translation(text: str) -> str:
        """回译增强: 中文→英文→中文"""
        # 使用翻译API
        en = translate(text, src='zh', dst='en')
        zh_back = translate(en, src='en', dst='zh')
        return zh_back
```

---

## 📊 三、性能优化

### 3.1 缓存机制

```python
from functools import lru_cache
import hashlib

class NLUCache:
    """NLU结果缓存"""

    def __init__(self, max_size=1000):
        self.cache = {}
        self.max_size = max_size

    def get(self, text: str):
        key = self._hash(text)
        return self.cache.get(key)

    def put(self, text: str, result: StructuredIntent):
        if len(self.cache) >= self.max_size:
            # LRU淘汰
            self.cache.pop(next(iter(self.cache)))

        key = self._hash(text)
        self.cache[key] = result

    @staticmethod
    def _hash(text: str) -> str:
        return hashlib.md5(text.encode()).hexdigest()
```

### 3.2 批处理

```python
class BatchNLUProcessor:
    """批量处理"""

    def process_batch(self, texts: List[str]) -> List[StructuredIntent]:
        """批量处理多个输入"""
        # 使用GPU批处理
        results = []
        batch_size = 32

        for i in range(0, len(texts), batch_size):
            batch = texts[i:i+batch_size]
            batch_results = self._process_batch_gpu(batch)
            results.extend(batch_results)

        return results
```

---

## ✅ 四、评估指标

```python
class NLUEvaluator:
    """NLU性能评估"""

    def evaluate(self, predictions, ground_truth):
        """完整评估"""
        return {
            'entity_extraction': self.eval_entity_extraction(predictions, ground_truth),
            'relation_extraction': self.eval_relation_extraction(predictions, ground_truth),
            'end_to_end': self.eval_end_to_end(predictions, ground_truth)
        }

    def eval_entity_extraction(self, pred, gt):
        """实体提取F1"""
        tp = len(set(pred.entities) & set(gt.entities))
        fp = len(set(pred.entities) - set(gt.entities))
        fn = len(set(gt.entities) - set(pred.entities))

        precision = tp / (tp + fp) if (tp + fp) > 0 else 0
        recall = tp / (tp + fn) if (tp + fn) > 0 else 0
        f1 = 2 * precision * recall / (precision + recall) if (precision + recall) > 0 else 0

        return {'precision': precision, 'recall': recall, 'f1': f1}
```

---

*遵循SOLID原则,模块化设计,易于扩展和维护*
