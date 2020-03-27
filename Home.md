# Sentinel详解

## 前言
Sentinel是分布式系统的流量防卫兵，以流量为切入点，从流量的控制、熔断降级、系统负载保护等多个维度保护服务的稳定性。

## 简介
Sentinel 具有以下特征:

- **丰富的应用场景**：Sentinel 承接了阿里巴巴近 10 年的双十一大促流量的核心场景，例如秒杀（即突发流量控制在系统容量可以承受的范围）、消息削峰填谷、集群流量控制、实时熔断下游不可用应用等。
- **完备的实时监控**：Sentinel 同时提供实时的监控功能。您可以在控制台中看到接入应用的单台机器秒级数据，甚至 500 台以下规模的集群的汇总运行情况。
- **广泛的开源生态**：Sentinel 提供开箱即用的与其它开源框架/库的整合模块，例如与 Spring Cloud、Dubbo、gRPC 的整合。您只需要引入相应的依赖并进行简单的配置即可快速地接入 Sentinel。
- **完善的 SPI 扩展点**：Sentinel 提供简单易用、完善的 SPI 扩展接口。您可以通过实现扩展接口来快速地定制逻辑。例如定制规则管理、适配动态数据源等。
Sentinel 的主要特性：

![50505538-2c484880-0aaf-11e9-9ffc-cbaaef20be2b.png](http://note.youdao.com/yws/res/2480/WEBRESOURCE9d14ce30e7a17d84f08319dd6192163a)

下面我们从源码入手，逐步深入剖析sentinel。

## 项目框架
![image](http://note.youdao.com/yws/res/2492/0CC57CA2475E48FC8EDFE4410F52A2C9)

- **sentinel-adapter** 适配器模块，主要实现对一些常用框架的适配
- **sentinel-benchmark** 基准测试模块，对核心代码的精准性提供基准测试
- **sentinel-cluster** 集群控制模块，主要提供集群限流控制功能
- **sentinel-core** 核心模块，限流、降级、系统保护等都在这里实现
- **sentinel-dashboard** 控制台模块，可以对连接上的sentinel客户端实现可视化的管理
- **sentinel-demo** 样例模块，可参考如何使用sentinel进行限流、降级等
- **sentinel-extension** 扩展模块，主要是对DataSource进行了部分扩展实现
- **sentinel-transport** 传输模块，提供了基本的监控服务端和客户端的API接口，以及一些基于不同库的实现
- **sentinel-yj** 根据目前业务的需要扩展的模块
    - **sentinel-yj-nocos** 主要是扩展了nacos，通过diamond支持持久化配置
    - **sentinel-yj-report** 限流日志采集上报模块，采集限流日志发送到kafka

## 深入分析

### 1、入口
```
com.alibaba.csp.sentinel.init.InitExecutor doInit
```
核心代码模块中，任何使用到限流功能，会通过上述入口，来使用SPI 技术，寻找实现了```InitFunc```的接口，并根据是否增加了```InitOrder```的注释来顺序执行初始化各个模块，++++*值越小越早被初始化*++++，未设置order，默认为==Integer.MAX_VALUE==。

- 限流系统初始化任何时候只会执行一次，所以担心在哪里调用限流逻辑。因Erlang系统内部集成了sentinel，所有初始化时扩展了init，需要使用Erlang系统的加载器来加载sentinel，为此修改了原有的初始化，增加了classload：
    ```
    public static void doInit(ClassLoader classLoader) {
        if (!initialized.compareAndSet(false, true)) {
            return;
        }
        try {
            ServiceLoader<InitFunc> loader = null;
            if(classLoader==null){
                loader = ServiceLoader.load(InitFunc.class);
            }else{
                initClassLoader = classLoader;
                loader = ServiceLoader.load(InitFunc.class,classLoader);
            }
            List<OrderWrapper> initList = new ArrayList<OrderWrapper>();
            for (InitFunc initFunc : loader) {
                RecordLog.info("[InitExecutor] Found init func: " + initFunc.getClass().getCanonicalName());
                insertSorted(initList, initFunc);
            }
            for (OrderWrapper w : initList) {
                w.func.init();
                RecordLog.info(String.format("[InitExecutor] Executing %s with order %d",
                    w.func.getClass().getCanonicalName(), w.order));
            }
        } catch (Exception ex) {
            RecordLog.warn("[InitExecutor] WARN: Initialization failed", ex);
            ex.printStackTrace();
        } catch (Error error) {
            RecordLog.warn("[InitExecutor] ERROR: Initialization failed with fatal error", error);
            error.printStackTrace();
        }
    }
    ```

上述代码中能够看出，==注册只会执行一次==，并且会对实现了InitFunc进行==排序==：```insertSorted```。

- 默认情况下通过SPI至实例化了```MetricCallbackInit```，这个类的作用是表示对限流采集新建回调监听的作用，对于====流量进入====（正常通过与限流生效）与==流量流出==进行监听操作。具体作用后面会详细讲述。
    ```
    @Override
    public void init() throws Exception {
        StatisticSlotCallbackRegistry.addEntryCallback(MetricEntryCallback.class.getCanonicalName(),
            MetricEntryCallback());
        StatisticSlotCallbackRegistry.addExitCallback(MetricExitCallback.class.getCanonicalName(),
            new MetricExitCallback());
    }
    ```
- 初始化完成，如何使用？
    - 为需要限流的资源（```resource```）建立一个唯一的（```unique```）名字==key==
    - 根据这个可以，建立限流规则
    - 使用限流核心模块提供的工具```SphU```的```entry```来为```key```申请一个限流的==token==。如果申请成功，则正常执行后续的资源，否则这里就会抛出```BlockException```的异常
    - 如果token申请下来了，就需要在使用完资源的时候关闭掉。

根据上诉的使用步骤，可以有如下的标注限流使用代码：
```
Entry entry = null;

try {
    entry = SphU.entry(KEY);
    // this is used resource
} catch (BlockException e1) {
    // ...
} catch (Exception e2) {
    // biz exception
} finally {
    if (entry != null) {
        entry.exit();
    }
}
```

上述描述限流入口需要做的操作，还有如何使用限流，使用方法比较规范。后续将深入token是如何申请的，又是为何申请不到抛出异常的。并且在申请过程中到底还做了什么时期，能够让```dashboard```模块采集到数据的。

### 2、限流准备

我们通过```SphU.entry(key)```这个进入到源码：
```
public static Entry entry(String name) throws BlockException {
    return Env.sph.entry(name, EntryType.OUT, 1, OBJECTS0);
}
```
可以看出底部调用了Env这个工具类里面的sph实例申请token
```
/**
 * Sentinel Env. This class will trigger all initialization for Sentinel.
 *
 * <p>
 * NOTE: to prevent deadlocks, other classes' static code block or static field should
 * NEVER refer to this class.
 * </p>
 *
 * @author jialiang.linjl
 */
public class Env {

    public static final Sph sph = new CtSph();

    static {
        // If init fails, the process will exit.
        InitExecutor.doInit();
    }

}
```
我们进入Env可以看出作用：这个是sentinel的环境工具，只用使用了sph，就会执行```static```，从而达到给整个sentinel进行注册的目的,==InitExecutor.doInit()==上述已经介绍了。

我们直接进入```CtSph.entry```：
```
@Override
public Entry entry(String name, EntryType type, int count, Object... args) throws BlockException {
    StringResourceWrapper resource = new StringResourceWrapper(name, type);
    return entry(resource, count, args);
}
```
- type: 这里要主要下==EntryType==他两个状态
    - IN：表示流量为流入流量
    - OUT：表示流出流量
> 这两个状态的作用，我们后续会讲到，这里要主要，如果在申请token的时候没有表名流量参数，则默认为OUT。这两个状态表示很重要，后续的限流与系统稳定性的判断都会使用到，这里先有个大概印象。

- count：访问资源的次数
- args：访问所带的参数

在看下后续的操作，新建了一个ResourceWrapper的包装类，把==name==和==type==封装起来了，wrapper有两个集成类：

- StringRecourceWrapper
- MethodResourceWrapper

最后进入的是```CtSph.entryWithPriority```,这个方法非常重要：
```
private Entry entryWithPriority(ResourceWrapper resourceWrapper, int count, boolean prioritized, Object... args)
        throws BlockException {
        Context context = ContextUtil.getContext();
        if (context instanceof NullContext) {
            // The {@link NullContext} indicates that the amount of context has exceeded the threshold,
            // so here init the entry only. No rule checking will be done.
            return new CtEntry(resourceWrapper, null, context);
        }

        if (context == null) {
            // Using default context.
            context = MyContextUtil.myEnter(Constants.CONTEXT_DEFAULT_NAME, "", resourceWrapper.getType());
        }

        // Global switch is close, no rule checking will do.
        if (!Constants.ON) {
            return new CtEntry(resourceWrapper, null, context);
        }

        ProcessorSlot<Object> chain = lookProcessChain(resourceWrapper);

        /*
         * Means amount of resources (slot chain) exceeds {@link Constants.MAX_SLOT_CHAIN_SIZE},
         * so no rule checking will be done.
         */
        if (chain == null) {
            return new CtEntry(resourceWrapper, null, context);
        }

        Entry e = new CtEntry(resourceWrapper, chain, context);
        try {
            chain.entry(context, resourceWrapper, null, count, prioritized, args);
        } catch (BlockException e1) {
            e.exit(count, args);
            throw e1;
        } catch (Throwable e1) {
            // This should not happen, unless there are errors existing in Sentinel internal.
            RecordLog.info("Sentinel unexpected exception", e1);
        }
        return e;
    }
```
上面的代码逻辑总共经历了这几步：

- ```ContextUtil.getContext```获取上下文环境```context```
- ```Constants.ON```根据是否改变了全局变量sentinel限流开关（默认打开）来决定是否在创建Entry的时候需不需要传入```chain```（后续展开对chain的讲解）
- ```lookProcessChain```加载==SlotChain==插槽链
- ```chain.entry```然后不断通过SlotChain来不断判断是否能够通过各个Slot，只要链路中有一个Slot不能通过，则会throw BlockException，然后不断的把这个Exception网上传，从而达到限流目的。

> 从上面的流程，可以看出，基本上已经走完了这个限流的流程，那么后面我们将不断的探索上面几个重要的流程做了什么事情。

#### 2.1 ContextUtil.getContext

Context 主要用来保存调用链当前状态的元数据的类，每次进入一个资源时，就会创建一个上下文。并且相同的资源名只会创建一个上下文。一个Context中包含了两个核心的对象：
- EntranceNode：调用链树
- Entry: 当前的入口

Sentinel使用ContextUtil工具类来获取context，ContextUtil第一次调用会执行static代码块，初始化一个默认的Context：
```
    static {
        // Cache the entrance node for default context.
        initDefaultContext();
    }

    private static void initDefaultContext() {
        String defaultContextName = Constants.CONTEXT_DEFAULT_NAME;
        EntranceNode node = new EntranceNode(new StringResourceWrapper(defaultContextName, EntryType.IN), null);
        Constants.ROOT.addChild(node);
        contextNameNodeMap.put(defaultContextName, node);
    }
```
追踪上述代码会得到一个context，名称是sentinel_default_context，调用链保存了一个无子链路，以名称为sentinel_default_context，流量类别为IN的调用链数。并且在此过程中，保存了一个全局的ROOT调用链，截止当前的树显示如下：

```
                machine_root / IN
                    /
                   /
    sentinel_default_context / IN
```

#### 2.2 lookProcessChain

```
ProcessorSlotChain chain = chainMap.get(resourceWrapper);
        if (chain == null) {
            synchronized (LOCK) {
                chain = chainMap.get(resourceWrapper);
                if (chain == null) {
                    // Entry size limit.
                    if (chainMap.size() >= Constants.MAX_SLOT_CHAIN_SIZE) {
                        return null;
                    }

                    chain = SlotChainProvider.newSlotChain();
                    Map<ResourceWrapper, ProcessorSlotChain> newMap = new HashMap<ResourceWrapper, ProcessorSlotChain>(
                        chainMap.size() + 1);
                    newMap.putAll(chainMap);
                    newMap.put(resourceWrapper, chain);
                    chainMap = newMap;
                }
            }
        }
        return chain;
```

- 根据资源名称从HashMap中获取属于当前资源的chain，第一次创建时，***会去判断限流资源使用量是否超过==6000==，超过了则返回null，++表示当前资源不进行限流操作++***。

- 加载SlotChain是要注意，如果有自己实现并且配置了SlotChainBuilder，则只会优选选择自己配置的第一个，其余的也无效。否则使用sentinel核心模块自己提供你的默认SlotChain的实现类：```DefaultSlotChainBuilder```
    ```
    List<SlotChainBuilder> list = new ArrayList<SlotChainBuilder>();
        boolean hasOther = false;
        for (SlotChainBuilder builder : LOADER) {
            if (builder.getClass() != DefaultSlotChainBuilder.class) {
                hasOther = true;
                list.add(builder);
            }
        }
        if (hasOther) {
            builder = list.get(0);
        } else {
            // No custom builder, using default.
            builder = new DefaultSlotChainBuilder();
        }
    ```
- DefaultSlotChainBuilder链的加载顺序：
    ```
    public ProcessorSlotChain build() {
        ProcessorSlotChain chain = new DefaultProcessorSlotChain();
        chain.addLast(new NodeSelectorSlot());
        chain.addLast(new ClusterBuilderSlot());
        chain.addLast(new LogSlot());
        chain.addLast(new StatisticSlot());
        chain.addLast(new AuthoritySlot());
        chain.addLast(new SystemSlot());
        chain.addLast(new FlowSlot());
        chain.addLast(new DegradeSlot());

        return chain;
    }
    ```
    插槽名|用途
    ---|---
    NodeSelectorSlot| 负责收集资源的路径，并将这些资源的调用路径，以树状结构存储起来，用于根据调用路径来限流降级；
    ClusterBuilderSlot|则用于存储资源的统计信息以及调用者信息，例如该资源的 RT, QPS, thread count 等等，这些信息将用作为多维度限流，降级的依据；
    LogSlot|发生限流时，进行日志输出到```sentinel-block.log```日志文件中
    StatisticsSlot|则用于记录，统计不同维度的 runtime 信息；
    SystemSlot|则通过系统的状态，例如 load1 等，来控制总的入口流量；
    AuthoritySlot|则根据黑白名单，来做黑白名单控制；
    FlowSlot|则用于根据预设的限流规则，以及前面 slot 统计的状态，来进行限流；
    DegradeSlot|则通过统计信息，以及预设的规则，来做熔断降级；
    
#### 2.3 创建CtEntry

上面的两步骤已经为限流逻辑已经准备好了```Context```和```chain```，最后一部就是准备Entry了。
准备过程中，会先保存流量进入的时间，然后不断的为Context中的Entry形成双向链式结构:
```
private void setUpEntryFor(Context context) {
        // The entry should not be associated to NullContext.
        if (context instanceof NullContext) {
            return;
        }
        this.parent = context.getCurEntry();
        if (parent != null) {
            ((CtEntry)parent).child = this;
        }
        context.setCurEntry(this);
    }
```
具体的结构如下：
![image](http://note.youdao.com/yws/res/2862/4EF5304928854882B5B2E230D3D151FA)

> 以上基本上就把所有的流量控制的准备工作已经走完，接下来我们就需要真正的进入限流核心部分。

#### 3、限流逻辑

上面已经介绍过了```SlotChain```调用链的构造流程，整个chain的结构如下：

![image](http://note.youdao.com/yws/res/2892/B0751B6DB720439BBC8E3A48909D70CF)

调用下一个Slot的操作
```
@Override
    public void fireEntry(Context context, ResourceWrapper resourceWrapper, Object obj, int count, boolean prioritized, Object... args)
        throws Throwable {
        if (next != null) {
            next.transformEntry(context, resourceWrapper, obj, count, prioritized, args);
        }
    }
```
在china调用entry时,先执行当前Slot的transformEntry
```
@Override
    public void entry(Context context, ResourceWrapper resourceWrapper, Object t, int count, boolean prioritized, Object... args)
        throws Throwable {
        first.transformEntry(context, resourceWrapper, t, count, prioritized, args);
    }
```
***++参数以正确的类型传递到下一级++***,
```

void transformEntry(Context context, ResourceWrapper resourceWrapper, Object o, int count, boolean prioritized, Object... args)
        throws Throwable {
        T t = (T)o;
        entry(context, resourceWrapper, t, count, prioritized, args);
    }
```
然后在调用下一个Slot的entry方法，循环执行这三部操作。
```
@Override
    public void fireEntry(Context context, ResourceWrapper resourceWrapper, Object obj, int count, boolean prioritized, Object... args)
        throws Throwable {
        if (next != null) {
            next.transformEntry(context, resourceWrapper, obj, count, prioritized, args);
        }
    }
```

上面这些类似的操作，有一个注意点：==每个Slot在进行fireEntry时都相应的做了自己的操作，要注意先执行下一个Slot的操作还是先进行自己的操作==。

> 接下来我们就逐一介绍核心模块默认提供的Slot链中的各个节点的具体操作项。
#### 3.1 NodeSelectorSlot

当前的插槽主要是功能是不断的记录资源的调用路径。这个Slot是先执行自己的操作，然后再调用下一个Solt的功能：
```
DefaultNode node = map.get(context.getName()); // 获取默认节点，key为context的名字
        if (node == null) {
            synchronized (this) {
                node = map.get(context.getName());
                if (node == null) {
                    node = new DefaultNode(resourceWrapper, null);
                    HashMap<String, DefaultNode> cacheMap = new HashMap<String, DefaultNode>(map.size());
                    cacheMap.putAll(map);
                    cacheMap.put(context.getName(), node);
                    map = cacheMap;
                }
                // Build invocation tree
                ((DefaultNode)context.getLastNode()).addChild(node);
            }
        }

        context.setCurNode(node);
        fireEntry(context, resourceWrapper, node, count, prioritized, args);
```

Context如果没有用主动设置name，则会使用```sentinal_default_context```作为context的名字，如果要改变，可以通过调用```ContextUtil.entry(name,origin)```来设置。

从上面的代码逻辑可以看出，首次会为资源创建一个节点，然后把这个节点挂载到context中的节点尾部，context初始节点是在创建context时生成的，这里可以到2.1节查看context的生成流程。context会把新建的node挂在Context entranceNode后面，就形成了如下图的结构：

```
                machine_root / IN
                    /
                   /
    sentinel_default_context / IN     <---entranceNode-- Context
                /                                           |
               /                                            |
DefaultNode("资源名称") / OUT      <--------------------- curEntry               
```

#### 3.2 ClusterBuilderSlot

用于存储资源的统计信息以及调用者信息，例如该资源的 RT, QPS, thread count等等，这些信息将用作为多维度限流，降级的依据。这个Slot是先执行自己的操作，然后再调用下一个Solt的功能：
```
if (clusterNode == null) {
            synchronized (lock) {
                if (clusterNode == null) {
                    // Create the cluster node.
                    clusterNode = new ClusterNode();
                    HashMap<ResourceWrapper, ClusterNode> newMap = new HashMap<>(Math.max(clusterNodeMap.size(), 16));
                    newMap.putAll(clusterNodeMap);
                    newMap.put(node.getId(), clusterNode);

                    clusterNodeMap = newMap;
                }
            }
        }
        node.setClusterNode(clusterNode);

        /*
         * if context origin is set, we should get or create a new {@link Node} of
         * the specific origin.
         */
        if (!"".equals(context.getOrigin())) {
            Node originNode = node.getClusterNode().getOrCreateOriginNode(context.getOrigin());
            context.getCurEntry().setOriginNode(originNode);
        }

        fireEntry(context, resourceWrapper, node, count, prioritized, args);
```
上述逻辑，如果当前node没有簇节点，则新建，并保存在以资源信息为key的HashMap中，并把当前的簇点告知node节点，属于哪个簇节点,状态图如下：
```
                machine_root / IN
                    /
                   /
    sentinel_default_context / IN     <---entranceNode-- Context
                /                                           |
               /                                            |
DefaultNode("nodeA") / OUT      <--------------------- curEntry   
              |
              |
         clusterNode <---- HashMap(key=nodeA/OUT)
```

如果设置了流量的来源，则会创建一个来源的采集node，并挂在到context的当前流量实例中，状态图如下：
```
                machine_root / IN
                    /
                   /
    sentinel_default_context / IN     <---entranceNode-- Context
                /                                           |
               /                                            |
DefaultNode("nodeA") / OUT      <--------------------- curEntry--originNode ----> originNode
              |
              |
         clusterNode <---- HashMap(key=nodeA/OUT)
```

#### 3.3 LogSlot

记录发生限流的日志，直接执行后续的Slot操作，如果发生限流，这里就会catch BlockException，然后把信息打印出来，最后也会把异常向上抛出：
```
try {
            fireEntry(context, resourceWrapper, obj, count, prioritized, args);
        } catch (BlockException e) {
            EagleEyeLogUtil.log(resourceWrapper.getName(), e.getClass().getSimpleName(), e.getRuleLimitApp(),
                context.getOrigin(), count);
            throw e;
        } catch (Throwable e) {
            RecordLog.warn("Unexpected entry exception", e);
        }
```
输出的目标文件在sentinel-block-log中：
![image](http://note.youdao.com/yws/res/3024/CA97B01F82D94B8DA5C84C149FDA7EEA)
日志含义：

index|例子|说明
---|---|---
1|2014-06-20 16:35:10|时间戳
2|1|该秒发生的第一个资源
3|sayHello(java.lang.String,long)|资源名称
4|XXXException|拦截的原因, 通常 FlowException 代表是被限流规则拦截，DegradeException 则表示被降级，SystemBlockException 则表示被系统保护拦截
5|default|生效规则的调用来源（参数限流中代表生效的参数）
6|origin|被拦截资源的调用者，可以为空
7|61,0|61 被拦截的数量，０无意义可忽略

#### 3.4 AuthoritySlot

由于StatisticSLot是先去执行后续的Slot，所以我们最后来剖析。AuthoritySlot是根据黑白名单，来做黑白名单控制，来看下面核心代码：
```
void checkBlackWhiteAuthority(ResourceWrapper resource, Context context) throws AuthorityException {
        Map<String, Set<AuthorityRule>> authorityRules = AuthorityRuleManager.getAuthorityRules();

        if (authorityRules == null) {
            return;
        }

        Set<AuthorityRule> rules = authorityRules.get(resource.getName());
        if (rules == null) {
            return;
        }

        for (AuthorityRule rule : rules) {
            if (!AuthorityRuleChecker.passCheck(rule, context)) {
                throw new AuthorityException(context.getOrigin(), rule);
            }
        }
    }
```

上面这段代码先从规则管理类中获取所有的规则，然后获取数据自己的规则，如果没有获取到规则直接放行，否则校验是否能够通信。

因为这里已经开始提及到了Rule规则，所以这里我们就来讲解这两步操作：

##### 3.4.1 获取所有的Rule
通过```AuthorityRuleManager```权限规则管理类来获取规则,权限规则管理类，主要的作用就是把所有资源的黑白名单管理起来，并且针对同一个资源设置了多个规则进行校验与去重操作，而且能够在调整了新的规则之后，通知AuthorityRuleManager进行实时更新。我们进入AuthorityRuleManager跟踪代码：

- 为当前的动态限流配置回调监听
    ```
    static {
            currentProperty.addListener(LISTENER);
        }
        
    // ------------
        
    ```
- 设置完回调监听，会加载配置项
    ```
    @Override
        public void configLoad(List<AuthorityRule> value) {
            Map<String, Set<AuthorityRule>> rules = loadAuthorityConf(value);

            authorityRules.clear();
            if (rules != null) {
                authorityRules.putAll(rules);
            }
            RecordLog.info("[AuthorityRuleManager] Load authority rules: " + authorityRules);
        }
    ```
- 对所有的资源对应的权限规则进行校验与去重操作，并按照资源名称以HashMap管理起来
    ```
    private Map<String, Set<AuthorityRule>> loadAuthorityConf(List<AuthorityRule> list) {
            Map<String, Set<AuthorityRule>> newRuleMap = new ConcurrentHashMap<>();

            if (list == null || list.isEmpty()) {
                return newRuleMap;
            }

            for (AuthorityRule rule : list) {
                if (!isValidRule(rule)) { // 判断是否是有效的规则
                    RecordLog.warn("[AuthorityRuleManager] Ignoring invalid authority rule when loading new rules: " + rule);
                    continue;
                }

                if (StringUtil.isBlank(rule.getLimitApp())) { // 这一步多余的，上面已经校验过了，不通过则一定不会走这
                    rule.setLimitApp(RuleConstant.LIMIT_APP_DEFAULT);
                }

                String identity = rule.getResource(); // 资源名称
                Set<AuthorityRule> ruleSet = newRuleMap.get(identity); // 资源名称作为key存储
                // putIfAbsent
                if (ruleSet == null) { // 只会留下未设置的资源
                    ruleSet = new HashSet<>();
                    ruleSet.add(rule);
                    newRuleMap.put(identity, ruleSet);
                } else { // 去重体日志提醒
                    // One resource should only have at most one authority rule, so just ignore redundant rules.
                    RecordLog.warn("[AuthorityRuleManager] Ignoring redundant rule: " + rule.toString());
                }
            }

            return newRuleMap;
        }
    ```
    这里需要强调的是，校验一个rule的有效性：***++rule不能为空、设置了资源名称、设置了正确的规则策略、设置了调用者++***

##### 4.3.2 根据所有的Rule来校验当前流量是否能够通过

通过资源名称从==AuthorityRuleManager==规则管理器中获取属于当前资源的所有规则，然后逐一进行```AuthorityRuleChecker.passCheck```校验操作:

```
static boolean passCheck(AuthorityRule rule, Context context) {
        String requester = context.getOrigin(); // 获取调用者

        // Empty origin or empty limitApp will pass.
        if (StringUtil.isEmpty(requester) || StringUtil.isEmpty(rule.getLimitApp())) {
            return true; // 如果未设置调用者，则当前流量不会对规则生效
        }

        // Do exact match with origin name.
        int pos = rule.getLimitApp().indexOf(requester);
        boolean contain = pos > -1;

        if (contain) {
            boolean exactlyMatch = false;
            String[] appArray = rule.getLimitApp().split(",");
            for (String app : appArray) {
                if (requester.equals(app)) {
                    exactlyMatch = true;
                    break;
                }
            }

            contain = exactlyMatch;
        }

        int strategy = rule.getStrategy();
        if (strategy == RuleConstant.AUTHORITY_BLACK && contain) { // 当前规则为黑名单，并且调用者被公布在限制的名单中，则校验不通过
            return false;
        }

        if (strategy == RuleConstant.AUTHORITY_WHITE && !contain) {// 当前规则为白名单，并且调用者未被公布在限制的名单中，则校验不通过
            return false;
        }

        return true; // 校验通过了。
    }
```
> 从上述代码逻辑中可以知道，在设置黑白名单规则时，***++同一个限制规则可以对多个调用者生效，多个调用者用英文逗号相隔，并且，在设置资源限流时，一定要指定资源名称，否则规则不生效++***。

操作完这两部之后，黑白名单校验如果不通过，则会抛出==AuthorityException==异常，然后后面的Slot也就不执行了，然后被LogSLot抓取到此异常。

#### 3.5 SystemSlot

- 模块一
- 模块二
- 。。。
### 实践
### 总结
