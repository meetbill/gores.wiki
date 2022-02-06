Welcome to the gores wiki!
```
```
gores.Launch(config, &tasks)
    |
    V
    // 构造函数，Cores 结构体, 保存配置和 Redis 连接池
    gores := NewGores(config)
    """
    // Gores represents the main Gores object that stores all configurations and connection with Redis
    type Gores struct {
        pool          *redis.Pool
        watchedQueues mapset.Set
        host          string
        config        *Config
    }
    """
    |
    V
    创建 queuesSet //使用的 golang-set 包(第三方)
    |
    |
    V
    // 构造函数
    dispatcher := NewDispatcher(gores, config, queuesSet)
    """
    // Dispatcher represents the dispatcher between Redis server and workers
    type Dispatcher struct {
        gores       *Gores
        maxWorkers  int
        jobChannel  chan *Job
        jobChan     chan *Job
        doneChannel chan int
        queues      mapset.Set
        timeout     int
    }
    """
    |
    |
    V
    // 启动 dispatcher
    err := dispatcher.Start(tasks)
        |
        |
        V
        // 创建 worker ，启动 worker（协程）
        worker := NewWorker(config, disp.queues, i+1)
        |
        |
        V
        // 从 Redis 队里中取消息，进行分发数据
        disp.dispatch(workers)
```
```