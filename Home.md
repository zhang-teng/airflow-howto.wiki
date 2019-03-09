# Key Conception
## DAG  
有向无环图。
- 能抽象绝大部分流程的概念。
- 在节点关系上是无环，但在DAG概念外可以做到有环。
### DAG技巧：
- default arguments  
本DAG内的概念，对所有Operators应用的arguments
- Context Manager  
可以使用with语句来让对应域下的所有Operators都隐式从属于该DAG

### DAG规则：Scope
向框架暴露的DAG应当在以文件的一级空间下  
即from <file_name> import <dag_object> 可触及的范围

## Operators


