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
与DAG的关联方式：  

    dag = DAG('my_dag', start_date=datetime(2016, 1, 1))
    # sets the DAG explicitly
    explicit_op = DummyOperator(task_id='op1', dag=dag)
    # deferred DAG assignment
    deferred_op = DummyOperator(task_id='op2')
    deferred_op.dag = dag
    # inferred DAG assignment (linked operators must be in the same DAG)
    inferred_op = DummyOperator(task_id='op3')
    inferred_op.set_upstream(deferred_op)

操作方式：  
比特位操作符：可用来对各个operator进行定向操作。  
当多个位操作符连起后，将会从左向右求值，并且每对操作以右侧operator为返回值。

