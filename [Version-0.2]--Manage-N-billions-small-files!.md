# 需求 二期

可以使用 rust 的 feature 功能来提供第二期的功能

```
#[cfg(feature = "management")]
```

主要是想做一些带前端的管理功能，在一个大集群内部去管理不同的数据集，类似于 docker 的 registry 那样管理所有的数据集：


```
service Controller {
    // NextStackID try to get next_stack id from controller.
    rpc NextStackID(google.protobuf.Empty) returns (StackID);

    // RegisterStackSource register stack_id to source.
    rpc RegisterStackSource(StackSourceReq) returns (google.protobuf.Empty);

    // DeRegisterStackSource deregister source from stack_id.
    rpc DeRegisterStackSource(StackSourceReq) returns (google.protobuf.Empty);

    // QueryRegisteredSource query registered source.
    rpc QueryRegisteredSource(StackID) returns (QueryRegisteredSourceResp);
}

```

有一个 next_stack_id 接口来获取唯一的 stack_id，然后用户写完数据集之后，可以把相关信息注册到服务里：

```
| stack_id | source | size | create_timestamp | .... |
|  101  | s3://test/demo.bs/ | 10240000 | ....
```

然后我们提供 CLI 工具和前端，去浏览管理这些数据集，方便后续功能的开发。

