目前整个框架包含2个核心派系。 控制器 (IController及其子类) 和 团队管理（StateTeamManager）。
其他相关的比较重要的就是抽象类AbstractState. 那么只要把这3个类的API理解。整个框架就so easy了。

# **IController Api**
它的api相当多。 毕竟代表了整个框架的核心api. 
必调用的api.
```java
    //设置状态器创建的工厂. 
    void setStateFactory(StateFactory<S, P> factory)
    //设置参数合并器.(一些实现类自动做了处理。)
     void setParameterMerger(ParameterMerger<P> merger) 
```

- ###  1, 首选是对状态的 '增删改查'. 相应的会导致State的生命周期方法被调用.Enter/Reenter/Exit
   分当前状态和全局状态(全局状态方法较少)。     
  - #### 增加: addState(int states, P extra) and addState(int states);
  - #### 删除：removeState(int states, P param) and removeState(int states).
  - #### 改：  setState(int newStates, P extra) and setState(int newStates).
  - #### 查，分当前状态和全局状态。
     - ##### 当前： getCurrentStates(List<S> outStates) and getCurrentStates() 
     - ##### 全局:  getGlobalStates(List<S> outStates) and  getGlobalStates().
- ### 2, 状态的互斥。
比如一个状态的enter可导致与之互斥状态的自动退出。
```java    
    //添加一组相互互斥的状态。即，任意2个状态之间互斥。
    addMutexState(int[] groupState) 
    //添加2组状态，组1的任意一个状态和 组2的所有状态互斥。 同理组2.
    setMutexState(int[] groupState1, int[] groupState2);
```
- ### 3， 事件锁定和解锁
比如我们写app常有这种需求。某个事件触发后，另外的事件将不再执行。直到该事件结束。
``` Java 
   //锁定指定的事件
   lockEvent(int... eventKeys)  
   // 解锁指定的事件. 
   unlockEvent(int...  keys)  
   // 指定的事件是否被锁定。
   isLockedEvent(int key) 
```
- ### 4, 更新
```java
 //更新状态和消息. 给定的延迟和参数。
 void update(long deltaTime,  P param);
```
- ### 5, 消息的处理.
```java
   // 分发消息给状态，通过指定的策略和作用域.
   boolean dispatchMessage(Message msg, @PolicyType byte policy, @ScopeFlags byte scope)
   //删除指定的消息
   void removeMessage(int what)
   void removeMessage(Message expect)
```
- ### 6, 其他包含状态的缓存，状态栈，共享参数等。
```java
    //设置是否启用状态栈。启用后可以返回到上一个状态。
    void setStateStackEnable(boolean enable)
    //设置是否启用状态对象的缓存。以避免重复创建。
    void setStateCacheEnabled(boolean enable)
    //设置共享参数， 每当设置后，对状态的'增删改查' 都会携带这个参数。
    void setShareStateParam(P param)  
    //设置是否启用团队。
    void setTeamEnabled(boolean enable)
```

# **StateTeamManager**(直接子类，DefaultStateTeamManager)
StateTeamManager 可以管理所有的团队， 并辅助管理它的成员。
- ### 对团队（team）的 'CRUD'


