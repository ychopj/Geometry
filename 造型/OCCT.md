## 数据结构
OCCT采用**几何与拓扑**分离的设计理念，拓扑结构（如面、边、顶点）描述形状的连接关系，而几何对象（如曲面、曲线、点）描述形状的数学定义。
### `TopoDS_Shape`
`TopoDS_Shape`不存储具体的图形信息，只是一个指向具体图形信息的句柄，是一个瞬态对象。
```C++
private:
  Handle(TopoDS_TShape) myTShape;
  TopLoc_Location myLocation;
  TopAbs_Orientation myOrient;
```

![[TopoDS_Shape.png]]
### `TopoDS_TShape`
`TopeDS_TShape`是一个持久对象，是拓扑数据结构中的实际数据存储部分。多个 `TopoDS_Edge` 可以共享同一个 `TopoDS_TEdge`，从而减少内存占用。`TopoDS_Edge` 作为句柄，提供了对底层数据的访问接口，但不会直接修改数据，保证了数据的安全性。
![[TopoShape_TShape.png]]
```C++
private:
  TopoDS_ListOfShape myShapes;//双向链表，存储拓扑形状
  Standard_Integer   myFlags;
```
`TopoDS_ListOfShape`双向链表用于存储拓扑图形，因此拓扑形状的集合在集合建模和操作中，经常需要动态改动，双向链表能够提供更高的灵活性和性能,更适合处理频繁修改的拓扑形状集合。双向链表在插入、删除和迭代器稳定性方面具有优势。`TopoDS_ListOfShape`存储的是`TopoDS_Shape`,也就是存储的是`TopoDS_TShape`的指针。

| 特性          | 双向链表（`NCollection_List`） | `std::vector`      |
| ----------- | ------------------------ | ------------------ |
| **插入和删除效率** | `O(1)`（任意位置）             | `O(n)`（中间或开头）      |
| **内存分配**    | 动态分配，无需连续内存              | 连续内存，可能重新分配        |
| **迭代器稳定性**  | 稳定（插入或删除后仍然有效）           | 可能失效（插入或删除后需要重新获取） |
| **随机访问**    | 不支持（需要遍历）                | 支持（时间复杂度 `O(1)`）   |
| **适用场景**    | 频繁插入和删除的动态集合             | 需要随机访问的静态或少量修改的集合  |

#### `TopoDS_TEdge`
`TopoDS_TEdge` 的实际数据存储和管理是通过 `BRep_TEdge` 类实现的。`BRep_TEdge` 存储了边的几何和拓扑数据，例如曲线表示、顶点信息等。`TopoDS_TEdge` 通过组合 `BRep_TEdge` 来访问这些数据。`TopoDS_TShape`通过`Brep_TEdge`类来管理曲线的表示(`Brep_ListOfCirveRepresentation`)，这些表示可以通过三维曲线、曲面上的二维曲线、投影曲线、点集等。
##### `BRep_TEdge`
`BRep_TEdge` 存储了边的几何表示，通常通过 `BRep_ListOfCurveRepresentation` 来实现。这个列表可以包含多种几何表示方式，例如：
- **三维曲线**：例如直线、圆弧、B样条曲线等。
- **二维参数空间曲线**：例如在曲面上的投影曲线。
- **离散点集**：例如通过点集近似的曲线。
```C++
private:
  Standard_Real myTolerance;
  Standard_Integer myFlags;
  BRep_ListOfCurveRepresentation myCurves;
```
#### `TopoDS_TFace`
表示拓扑模型中的面（Face），面是拓扑结构中的二维元素，通常用于表示曲面或曲面的边界。`BRep_TFace` 是 `TopoDS_TFace` 的派生类，用于表示边界表示模型中的面。
##### `BRep_TFace`
`BRep_TFace` 是用于表示 **边界表示（BRep）** 模型中的面（Face）的类。`BRep_TFace` 中的私有数据成员用于存储面的几何信息.
```C++
private:
  Poly_ListOfTriangulation myTriangulations; //三角化列表
  Handle(Poly_Triangulation) myActiveTriangulation; //当前活动的三角剖分
  Handle(Geom_Surface) mySurface; //几何曲面
  TopLoc_Location myLocation; //存储面的位置和方向
  Standard_Real myTolerance;//容差
  Standard_Boolean myNaturalRestriction; //自然限制
```
#### `TopoDS_TWire`
拓扑模型中的线框，是由多条边组成的闭合环，用于表示面（Face）的边界。
`TopoDS_TWire`中没有单独定义成员变量来存储边，而是通过OCCT的**拓扑数据结构**来管理其子形状（边）。它继承自 `TopoDS_TShape`，并使用 `TopoDS_TShape` 的子形状管理功能来表示多个边围成的线框。通过 `TopExp_Explorer` 或 `BRep_Tool`，可以方便地遍历和操作线框中的边。这种设计使得 OCCT 的拓扑结构更加灵活和高效。
#### `Topo_TShell`
`TopoDS_TShell` 继承自 `TopoDS_TShape`，并利用 OCCT 的拓扑层次结构来表示 **壳（Shell）**。壳是由多个面（Face）组成的闭合曲面，用于表示体（Solid）的边界。
#### `TopoDS_TSolid`
表示拓扑模型中的体（Solid），体是由壳组成的闭合三维空间，通常用于表示实体对象。
#### `TopoDS_TCompound`
表示拓扑模型中的复合体（Compound）,复合体是由多个拓扑形状（如顶点、边、面、体等）组成的集合。
#### `TopoDS_TCompSolid`
拓扑模型中的复合体（Composite Solid）,复合体是由多个体（Solid）组成的集合。

---

### `TopoDS_Builder`
 **作用**
`TopoDS_Builder` 是一个 **拓扑数据结构（Topological Data Structure）** 工具类，用于操作拓扑形状的层次结构和连接关系。它不涉及几何对象，仅用于管理拓扑形状的构建和修改。
 **特点**
1. **拓扑数据结构的核心工具**:
    - `TopoDS_Builder` 是 OCCT 中拓扑数据结构的核心工具之一。
    - 它负责管理拓扑形状的层次结构和连接关系。
2. **仅操作拓扑**:
    - 不涉及几何对象（如曲线、曲面），仅用于操作拓扑形状（如顶点、边、面、体）。
3. **底层操作**:
    - 提供了底层的拓扑构建和修改功能，适合需要精细控制的场景。
4. **无状态**:
    - `TopoDS_Builder` 是一个无状态的工具类，所有操作都是通过静态方法或对象方法完成的。
 **主要功能**
- 创建拓扑形状（如顶点、边、面、体）。
- 修改拓扑形状的层次结构和连接关系。
**数据结构**
```C++
public:
	DEFINE_STANDARD_ALLOC
	void MakeWire (TopoDS_Wire& W) const;
	void MakeShell (TopoDS_Shell& S) const;
	void MakeSolid (TopoDS_Solid& S) const;
	void MakeCompSolid (TopoDS_CompSolid& C) const;
	void MakeCompound (TopoDS_Compound& C) const;
	Standard_EXPORT void Add (TopoDS_Shape& S, const TopoDS_Shape& C) const;
	Standard_EXPORT void Remove (TopoDS_Shape& S, const TopoDS_Shape& C) const;
protected:
  Standard_EXPORT void MakeShape (TopoDS_Shape& S, const Handle(TopoDS_TShape)& T) const;
private:
};
```
#### `BRep_Builder`
 **作用**
`BRep_Builder` 是一个 **边界表示（BRep）** 工具类，用于直接操作拓扑数据结构（如顶点、边、面、体等）。它提供了基本的拓扑构建和修改功能，并将几何对象（如曲线、曲面）与拓扑形状关联。
 **特点**
1. **边界表示的核心工具**:
    - `BRep_Builder` 是 OCCT 中边界表示模型的核心工具之一。
    - 它负责将几何对象与拓扑形状关联，并管理拓扑结构的构建和修改。
2. **操作拓扑和几何**:
    - 不仅可以操作拓扑形状（如创建边、面、体），还可以将几何对象（如曲线、曲面）与拓扑形状关联。
3. **底层操作**:
    - 提供了底层的拓扑构建和修改功能，适合需要精细控制的场景。
4. **无状态**:
    - `BRep_Builder` 是一个无状态的工具类，所有操作都是通过静态方法或对象方法完成的。
 **主要功能**
- 创建拓扑形状（如顶点、边、面、体）。
- 将几何对象（如曲线、曲面）与拓扑形状关联。
- 修改拓扑形状的属性（如容差、方向）。
**数据结构**
```C++
public:
	DEFINE_STANDARD_ALLOC
	Standard_EXPORT void MakeFace (TopoDS_Face& F) const;
	Standard_EXPORT void MakeEdge (TopoDS_Edge& E) const;
	Standard_EXPORT void MakeVertex (TopoDS_Vertex& V) const;
protected:
private:
```
#### 构建例程 
- 创建一个没有边界的曲面
```C++
 // 创建一个几何平面
gp_Pln plane(gp_Pnt(0, 0, 0), gp_Dir(0, 0, 1)); // 通过原点和法向定义平面
Handle(Geom_Plane) geomPlane = new Geom_Plane(plane);

// 创建四个点，定义一个矩形
gp_Pnt p1(0, 0, 0);
gp_Pnt p2(10, 0, 0);
gp_Pnt p3(10, 10, 0);
gp_Pnt p4(0, 10, 0);

// 创建四条边
TopoDS_Edge edge1 = BRepBuilderAPI_MakeEdge(p1, p2).Edge();
TopoDS_Edge edge2 = BRepBuilderAPI_MakeEdge(p2, p3).Edge();
TopoDS_Edge edge3 = BRepBuilderAPI_MakeEdge(p3, p4).Edge();
TopoDS_Edge edge4 = BRepBuilderAPI_MakeEdge(p4, p1).Edge();

// 创建线框
BRep_Builder builder;
TopoDS_Wire wire;
builder.MakeWire(wire);
builder.Add(wire, edge1);
builder.Add(wire, edge2);
builder.Add(wire, edge3);
builder.Add(wire, edge4);

// 创建面
TopoDS_Face face;
builder.MakeFace(face, geomPlane, Precision::Confusion()); // 设置几何曲面和容差
builder.Add(face, wire); // 添加线框作为面的边界
```
- 创建一个有边界的曲面
```C++
// 创建一个几何平面
gp_Pln plane(gp_Pnt(0, 0, 0), gp_Dir(0, 0, 1)); // 通过原点和法向定义平面
Handle(Geom_Plane) geomPlane = new Geom_Plane(plane);

// 创建四个点，定义一个矩形
gp_Pnt p1(0, 0, 0);
gp_Pnt p2(10, 0, 0);
gp_Pnt p3(10, 10, 0);
gp_Pnt p4(0, 10, 0);

// 创建四条边
BRep_Builder builder;
TopoDS_Edge edge1, edge2, edge3, edge4;

// 创建第一条边
Handle(Geom_Line) line1 = new Geom_Line(p1, gp_Dir(1, 0, 0));
Handle(BRep_TEdge) tEdge1 = new BRep_TEdge();
tEdge1->Curve(line1, Precision::Confusion());
builder.MakeEdge(edge1, tEdge1);

// 创建第二条边
Handle(Geom_Line) line2 = new Geom_Line(p2, gp_Dir(0, 1, 0));
Handle(BRep_TEdge) tEdge2 = new BRep_TEdge();
tEdge2->Curve(line2, Precision::Confusion());
builder.MakeEdge(edge2, tEdge2);

// 创建第三条边
Handle(Geom_Line) line3 = new Geom_Line(p3, gp_Dir(-1, 0, 0));
Handle(BRep_TEdge) tEdge3 = new BRep_TEdge();
tEdge3->Curve(line3, Precision::Confusion());
builder.MakeEdge(edge3, tEdge3);

// 创建第四条边
Handle(Geom_Line) line4 = new Geom_Line(p4, gp_Dir(0, -1, 0));
Handle(BRep_TEdge) tEdge4 = new BRep_TEdge();
tEdge4->Curve(line4, Precision::Confusion());
builder.MakeEdge(edge4, tEdge4);

// 创建线框
TopoDS_Wire wire;
builder.MakeWire(wire);
builder.Add(wire, edge1);
builder.Add(wire, edge2);
builder.Add(wire, edge3);
builder.Add(wire, edge4);

// 创建面
TopoDS_Face face;
builder.MakeFace(face, geomPlane, Precision::Confusion()); // 设置几何曲面和容差
builder.Add(face, wire); // 添加线框作为面的边界
```
#### `MakeShape()`
**`MakeShape`** 是 **`BRep_Builder`** 类中的一个关键函数，用于将底层的拓扑形状对象（如 `BRep_TFace`、`BRep_TEdge` 等）与高层的拓扑形状（如 `TopoDS_Face`、`TopoDS_Edge` 等）关联起来。它的作用是将底层的拓扑数据结构与高层的拓扑形状绑定,从而形成一个完整的拓扑结构。

---
### `BRep_Tool`
`TopoDS_TShape`有两个派生类`BRep_TEdge` 和`BRep_TFace`，通过这两个派生类，实现几何信息和拓扑信息的结合。
`BRep_` 模块提供了 **边界表示（Boundary Representation, BRep）**，用于表示几何模型的拓扑和几何信息。
 **作用**:
- 表示几何模型的拓扑结构（如顶点、边、面、体）。
- 将几何对象（`Geom_`）与拓扑结构（`TopoDS_`）关联起来。
**主要类**:
- `BRep_TEdge`: 表示边的拓扑类。
- `BRep_TFace`: 表示面的拓扑类。
- `BRep_Builder`: 用于构建和修改拓扑结构。
- `BRep_Tool`: 提供从拓扑结构中获取几何信息的工具。
 **特点**:
- 基于 `Geom_` 模块，使用 `Geom_` 类表示几何信息。
- 与 `TopoDS_` 模块紧密集成，表示拓扑结构。

### `BRep_CurveRepresentation`
所有曲线表示类的基类。定义了曲线在BRep中的基本属性和方法。
![[BRep_CurveRepresentation.png]]
```C++
protected:
  Standard_EXPORT BRep_CurveRepresentation(const TopLoc_Location& L);
  TopLoc_Location myLocation;
```
#### `BRep_CurveOn2Surface`
在两个曲面上的曲线，用于描述两个曲面相交的曲线
```C++
private:
  Handle(Geom_Surface) mySurface;
  Handle(Geom_Surface) mySurface2;
  TopLoc_Location myLocation2;
  GeomAbs_Shape myContinuity;
```
#### `BRep_GCurve`
用于表示基于参数化曲线的几何表达，存储参数化曲线`(Gemo_Curve)`
```C++
protected:
  Standard_EXPORT BRep_GCurve(const TopLoc_Location& L, const Standard_Real First, const Standard_Real Last);
private:
  Standard_Real myFirst;
  Standard_Real myLast;
  ```
- **`First()`**：获取曲线的起始参数。
- **`Last()`**：获取曲线的终止参数。
###### `BRep_Curve3D`
独立三维曲线（直线、圆弧、B样条曲线等）

```C++
public:
	Standard_EXPORT BRep_Curve3D(const Handle(Geom_Curve)& C, const TopLoc_Location& L);
private:
  Handle(Geom_Curve) myCurve;
```
###### `BRep_CurveOnSurface`
位于单个曲面上的曲线
```C++
protected:
  gp_Pnt2d myUV1;
  gp_Pnt2d myUV2;
private:
  Handle(Geom2d_Curve) myPCurve;
  Handle(Geom_Surface) mySurface;
```
#### `BRep_Polygon3D`
三维空间中多边形
```C++
private:
  Handle(Poly_Polygon3D) myPolygon3D;
```
#### `BRep_PolygonOnSurface`
位于曲面上的多边形
```C++
private:
  Handle(Poly_Polygon2D) myPolygon2D;
  Handle(Geom_Surface) mySurface;
```
#### `BRep_PolygonOnTriangulation`
在三角剖分上的多边形
```C++
private:
  Handle(Poly_PolygonOnTriangulation) myPolygon;
  Handle(Poly_Triangulation) myTriangulation;
```

---
### `Geom_Geometry`
`Geom_` 模块提供了 **几何对象（Geometric Objects）**，用于表示复杂的曲线和曲面。
 **作用**:
- 表示曲线（如直线、圆弧、B样条曲线）和曲面（如平面、圆柱面、B样条曲面）。
- 提供几何对象的参数化、求值、导数和连续性等功能。
 **主要类**:
- `Geom_Curve`: 表示几何曲线的基类。
- `Geom_Surface`: 表示几何曲面的基类。
- `Geom_Line`: 表示三维空间中的直线。
- `Geom_Circle`: 表示三维空间中的圆。
- `Geom_BSplineCurve`: 表示 B 样条曲线。
 **特点**:
- 基于 `gp_` 模块，使用 `gp_` 类表示基本几何对象。
- 提供更复杂的几何表示和操作
![[Geom_Geometry.png]]
#### `Geom_Curve`
所有曲线类的基类，定义了曲线的通用属性和方法
![[Geom_Curve.png]]
##### `Geom_Line`
```C++
public:
  Standard_EXPORT Geom_Line(const gp_Ax1& A1);
  Standard_EXPORT Geom_Line(const gp_Lin& L);
  Standard_EXPORT Geom_Line(const gp_Pnt& P, const gp_Dir& V);
private:
  gp_Ax1 pos; //三维轴
```
##### `Geom_Conic`
圆锥曲线基类
```C++
protected:
  gp_Ax2 pos; //三维坐标系
```
###### `Geom_Circle`
三维空间中的圆
```C++
public:
  Standard_EXPORT Geom_Circle(const gp_Circ& C);
  Standard_EXPORT Geom_Circle(const gp_Ax2& A2, const Standard_Real Radius);
private:
  Standard_Real radius;
```
###### `Geom_Ellipse`
椭圆
```C++
public:
  Standard_EXPORT Geom_Ellipse(const gp_Elips& E);
  Standard_EXPORT Geom_Ellipse(const gp_Ax2& A2, const Standard_Real MajorRadius, const Standard_Real MinorRadius);
private:
  Standard_Real majorRadius;
  Standard_Real minorRadius;
```
###### `Geom_Parabola`
抛物线
```C++
public:
  Standard_EXPORT Geom_Parabola(const gp_Parab& Prb);
  Standard_EXPORT Geom_Parabola(const gp_Ax2& A2, const Standard_Real Focal);
  Standard_EXPORT Geom_Parabola(const gp_Ax1& D, const gp_Pnt& F);
private:
  Standard_Real focalLength;
```
###### `Geom_Hyperbola`
双曲线
```C++
public:
  Standard_EXPORT Geom_Hyperbola(const gp_Hypr& H);
  Standard_EXPORT Geom_Hyperbola(const gp_Ax2& A2, const Standard_Real MajorRadius, const Standard_Real MinorRadius);
private:
  Standard_Real majorRadius;
  Standard_Real minorRadius;
```
##### `Geom_BoundedCurve`
所有有界曲线的基类
###### `Geom_BSplineCurve`
B样条曲线
###### `Geom_BezierCurve`
贝塞尔曲线
###### `Geom_TrimmedCurve`
修剪曲线的类，通过对基曲线进行参数范围限制，生成基曲线的子集。
##### `Geom_OffsetCurve`
偏移曲线
##### `ShapeExtend_ComplexCurve`
复杂曲线，通常由多条曲线组合而成
#### `Geom_Surface`
所有曲面类的基类，定义了曲面的通用属性和方法，如参数化、求值、导数和连续性等
![[Geom_Surface.png]]
##### `GeomPlate_Surface`
几何板生成的曲面，通常用于拟合或插值
##### `Geom_BoundedSurface`
所有有界曲面的基类
###### `Geom_BezierSurface`
贝塞尔曲面
###### `Geom_BSplineSurface`
B样条曲面
###### `Geom_RectangularTrimmedSurface`
修剪曲面
##### `Geom_ElementarySurface`
所有基本曲面（如平面、圆柱面、圆锥面等）的基类
```C++
protected:
  gp_Ax3 pos; //三维坐标系（可切换左右手）
```
###### `Geom_Plane`
平面
```C++
public:
  Standard_EXPORT Geom_Plane(const gp_Ax3& A3);
  Standard_EXPORT Geom_Plane(const gp_Pln& Pl);
  Standard_EXPORT Geom_Plane(const gp_Pnt& P, const gp_Dir& V);
  //!   Ax + By + Cz + D = 0.0
  //! Raised if Sqrt (A*A + B*B + C*C) <= Resolution from gp
  Standard_EXPORT Geom_Plane(const Standard_Real A, const Standard_Real B, const Standard_Real C, const Standard_Real D);
```
###### `Geom_CylindricalSurface`
圆柱面
```C++
public:
  Standard_EXPORT Geom_CylindricalSurface(const gp_Ax3& A3, const Standard_Real Radius);
  Standard_EXPORT Geom_CylindricalSurface(const gp_Cylinder& C);
private:
  Standard_Real radius;
```
###### `Geom_ConicalSurface`
圆锥面
```C++
private:
  Standard_Real radius;
  Standard_Real semiAngle;
```
###### `Geom_SphericalSurface`
球面
```C++
public:
	  Standard_EXPORT Geom_ConicalSurface(const gp_Ax3& A3, const Standard_Real Ang, const Standard_Real Radius);
  Standard_EXPORT Geom_ConicalSurface(const gp_Cone& C);
private:
  Standard_Real radius;
```
###### `Geom_TodoidalSurface`
圆环面
```C++
public:
  Standard_EXPORT Geom_ToroidalSurface(const gp_Ax3& A3, const Standard_Real MajorRadius, const Standard_Real MinorRadius);
  Standard_EXPORT Geom_ToroidalSurface(const gp_Torus& T);
private:
  Standard_Real majorRadius;
  Standard_Real minorRadius;
```
##### `Geom_SweptSurface`
扫掠曲面（如线性拉伸曲面、旋转曲面）的基类
```C++
protected:
  Handle(Geom_Curve) basisCurve;
  gp_Dir direction;
  GeomAbs_Shape smooth;
```
###### `Geom_SurfaceOfLinearExtrusion`
表示通过拉伸一条曲线生成的线性拉伸曲面
```C++
public:
  Standard_EXPORT Geom_SurfaceOfLinearExtrusion(const Handle(Geom_Curve)& C, const gp_Dir& V);
private:
  Handle(GeomEvaluator_SurfaceOfExtrusion) myEvaluator;
```
###### `Geom_SurfaceOfRevolution`
表示通过旋转一条曲线生成的旋转曲面
```C++
public:
  Standard_EXPORT Geom_SurfaceOfRevolution(const Handle(Geom_Curve)& C, const gp_Ax1& A1);
private:
  Handle(GeomEvaluator_SurfaceOfRevolution) myEvaluator;
  gp_Pnt loc;
```
##### `ShapeExtend_CompositeSurface`
复合曲面
##### `Geom_OffsetSurface`
偏移曲面

---
### `gp_XXXX`
`gp_` 开头的类是 **几何基元类（Geometric Primitive Classes）**，用于表示基本的几何对象和操作。这些类提供了几何计算的核心功能，例如点、向量、矩阵、坐标系、曲线和曲面的基本定义和操作。`gp_` 是 "Geometric Primitive" 的缩写。`gp_` 类是 OCCT 中用于表示基本几何对象和操作的类，包括点、向量、坐标系、几何变换、曲线和曲面等。它们是 OCCT 几何模块的基础，提供了轻量级、高性能的几何计算功能。`gp_` 类与其他模块（如 `Geom_`、`BRep_`、`TopoDS_`）紧密集成，是 OCCT 几何建模和操作的核心组成部分。
`gp_` 模块提供了 **几何基元（Geometric Primitives）**，用于表示基本的几何对象和操作。
**作用**:
- 表示点、向量、直线、平面、坐标系等基本几何对象。
- 提供几何计算功能，例如距离计算、投影、变换等。
 **主要类**:
- `gp_Pnt`: 表示三维空间中的点。
- `gp_Vec`: 表示三维空间中的向量。
- `gp_Lin`: 表示三维空间中的直线。
- `gp_Pln`: 表示三维空间中的平面。
- `gp_Trsf`: 表示几何变换（如平移、旋转、缩放）。
 **特点**:
- 轻量级，不依赖于其他模块。
- 主要用于几何计算和基本几何对象的表示。
### `BRepBuilderAPI_MakeShape`
BRepBuilderAPI底层是通过封装BRep_Builder实现的。
```C++
protected:
  Standard_EXPORT BRepBuilderAPI_MakeShape();
  TopoDS_Shape myShape;
  TopTools_ListOfShape myGenerated;
```
![[BRepBuilderAPI_MakeShape.png]]
#### `BRepBuilderAPI_MakeEdge`
```C++
private:
  BRepLib_MakeEdge myMakeEdge;
```
#### `BRepBuilderAPI_MakeFace`
#### `BRepBuilderAPI_MakePolygon`
#### `BRepBuilderAPI_MakeWire`
**构建步骤**
- 添加边:
	使用 Add() 方法将边添加到线框中。
	边必须按顺序添加，确保前一条边的终点是后一条边的起点。
- 检查连接性:
	BRepBuilderAPI_MakeWire 会自动检查边的连接性。
	如果边不连接，线框构建将失败。
- 形成闭合环:
	线框必须是一个闭合环，即第一条边的起点是最后一条边的终点。
	如果边不形成闭合环，线框构建将失败。
- 获取线框:
	使用 Wire() 方法获取构建的线框。

#### `BRepBuilderAPI_MakeShell`
#### `BRepBuilderAPI_MakeSolid`

### `BRepLib_MakeShape`
提供了通用的形状构建功能，例如获取生成的形状`Shape()`方法
```C++
protected:
  Standard_EXPORT BRepLib_MakeShape();
  TopoDS_Shape myShape;
  TopTools_ListOfShape myGenFaces;
  TopTools_ListOfShape myNewFaces;
  TopTools_ListOfShape myEdgFaces;
```
![[BRep_MakeShape.png]]
#### `BRepLib_MakeEdge`
```C++
private:
  BRepLib_EdgeError myError;
  TopoDS_Vertex myVertex1;
  TopoDS_Vertex myVertex2;
```
#### `BRep_MakeWire`
```C++
private:
  BRepLib_WireError myError;
  TopoDS_Edge myEdge;
  TopoDS_Vertex myVertex;
  TopTools_IndexedMapOfShape myVertices;
  TopoDS_Vertex FirstVertex;
  TopoDS_Vertex VF;
  TopoDS_Vertex VL;
```
#### `BRep_MakeFace`
```C++
private:
  BRepLib_FaceError myError;
```
#### `BRep_MakeShell`
```C++
public:
  Standard_EXPORT BRepLib_MakeShell();
  Standard_EXPORT BRepLib_MakeShell(const Handle(Geom_Surface)& S, const Standard_Boolean Segment = Standard_False);
  Standard_EXPORT BRepLib_MakeShell(const Handle(Geom_Surface)& S, const Standard_Real UMin, const Standard_Real UMax, const Standard_Real VMin, const Standard_Real VMax, const Standard_Boolean Segment = Standard_False);
private:
  BRepLib_ShellError myError;
```
#### `BRep_MakeSolid`

#### `BRep_MakeVertex`
### 总结

