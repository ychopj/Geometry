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

class Scene{
	-std::vector<std::shared_ptr<Entity3D>> m_entities
	-std::unique_ptr<Octree> m_octree
}

class OctreeNode{
	-std::array<std::unique_ptr<OctreeNode>,8> m_children
	-std::vector<std::shared_ptr<Entity3D>> m_entities
	-aabb3 m_region

	+void Insert()
	+void Remove()
}

class Octree
{
	-std::unique_ptr<OctreeNode>
	
	+void Insert()
	+void Remove()
}


class HLRSystem{
	-Scene m_scene
	-vec3 m_dir
	
	+void Execute(const vec3& p_dir)
	+std::vector<hlr_data_t> GetHLRResultData()
	-void generateOutlines()
	-void edgeWalk()
	-void rayHit()
	-void optimizeHLRLineResult()
	-void optimizeHLRArcResult()
}

HLRSystem "1" o-- "1" Scene
Scene "1" o-- "1" Octree 
Octree *-- OctreeNode
OctreeNode o-- Entity3D
Scene "1" o-- "n" Entity3D 

```

