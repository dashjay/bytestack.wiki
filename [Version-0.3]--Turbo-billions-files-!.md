## Turbo !!!

> 和研究员们讨论过之后他们提出了训练的时候经常几十张卡，10 十几台机器一起训练，然后读取数据的速度太慢影响了数据的 IOPS，严重拖慢训练速度！

```
service Controller {
    // NextStackID try to get next_stack id from controller.
    rpc NextStackID(google.protobuf.Empty) returns (StackID);

    ........

    // LocateStack help user find where the stack placed.
    rpc LocateStack(StackID) returns (PreLoadAssignments);

    // PreLoad help user to do preload or unpreload stack to bserver
    rpc PreLoad(CallPreLoadReq) returns (PreLoadAssignments);
}

```

提供了两个接口来对数据进行 PreLoad 和 Locate（这里可以提一最 Facebook 的访问模型

<img width="389" alt="Screen Shot 2023-07-15 at 22 29 37" src="https://github.com/dashjay/bytestack/assets/45532257/d5dc25e2-76ab-415b-ae08-33a77eb66dc3">

我们的访问模型实在是科技含量太低了哈哈哈！！

```
// turbo server

message MaintainReq{
    // provides all kind of secrets for accessing data from source
    // please deploy this service with TLS, for not transfering in plain text.
    map<string, bytes> secrets = 1;
    repeated PreLoadTask tasks = 2;
}

message MaintainResp {
    repeated PreLoadTaskStatus tasks_status = 1;
}

```

manager(controller) 定期通过声明式语意来 makesure 所有的文件都被加载到 nvme 上，并且构建好索引，对外提供类似 redis 的服务：

可以用这个库或者自己实现一个：[https://github.com/tidwall/redcon.rs](https://github.com/tidwall/redcon.rs) 这样就不需要复杂冗余的 http/1.1 和难以维护的 grpc 服务了，用户可以用 redis client 来轻松访问数据：

```

先用 manager 的 locate 请求，确定一下数据的位置：

telnet turbo:8080
GET 107,10003cc6c041
.........
```

然后后面的工作就是需要提供各种 binding 或者库来 acccess 数据：
- python
- golang
- c/c++
- ...

然后开发者们就可以快速使用我们的系统了，优势：
- 可靠性问题不需要我们自己解决，可以一来共有用或者 ceph-rgw 或者 minio
- 服务简单，部署运维难度非常低，一个 mongodb 集群，一个 controller 还可以支持 HA（因为无状态的，一致性压力都给 Mongodb transaction 来承担）
- SDK 丰富，读写的 SDK 支持多语言