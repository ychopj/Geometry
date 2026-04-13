## 概念
RTTI(Run Time Identification)即通过运行时类型识别，程序能够使用基类的指针或引用来检车这些指针或引用所指向的实际对象。
C++要想获得运行时类型信息，只能通过RTTI机制，并且C++最终生成的代码是直接与机器相关的。
## typeid和dynamic_cast操作符
RTTI提供了两个非常有用的操作符：typeid和dynamic_cast。
typeid操作符，返回指针和引用所指的实际类型；
dynamic_cast操作符，将基类类型的指针或引用安全地转换为其派生类类型的指针或引用。