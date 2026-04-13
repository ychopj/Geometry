在DGE中Entity作为最终的模型承载数据

```plantuml
	class Entity3D{
		-std::vector<Ref<Shape>>  m_shapes
		-std::weak_ptr<Entity3D>  m_parent
		-std::vector<Ref<entity3D>> m_children
		-crd3 m_localTransform;
		-aabb3 m_cachedWorldAABB;
		-bool m_transformDirty;
		-bool m_aabbDirty;
		+void AddShape(Ref<Shape> p_shape)
		+bool RemoveShape(const Ref<Shape>& p_shape)
		+GetShapes()
	}
	class Shape{
	}
	class Solid{
	}
	class Curve
	class Surface
	class Box
	class Shpere
	Entity3D"1" o-- "n"Shape : contains
	Shape <|-- Solid
	Shape <|-- Curve
	Shape <|-- Surface
	Solid <|-- Box
	Solid <|-- Shpere
	
```


