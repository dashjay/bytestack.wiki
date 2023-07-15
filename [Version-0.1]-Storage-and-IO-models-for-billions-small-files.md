# 简介

## 需求
AI 大模型训练过程，CV 模型训练过程中产生的需求。前两天从阿里那边借来一份数据大概 250T 左右的总数据包含什么：[laion-5b](https://laion.ai/blog/laion-5b/) 还有一些其他的，结果下载和上传，使用了好几个月，耗费了非常大的成本！！！

## 如何存储 1 亿多个文件？
- 元数据问题：存储一个文件的元数据所需的空间是一定的，如果单个文件的尺寸越小，那么大量文件中，元数据的整个占比就会越大。
- 索引问题：几亿个文件的索引是一个很大的问题。
- 可靠性问题和容量问题：元数据部分的可靠性非常重要，数据部分的容量占用问题应该如何解决？

## 已有的可借鉴的方案：
- facebook haystack [《Finding a needle in Haystack: Facebook’s photo storage》](https://www.usenix.org/legacy/events/osdi10/tech/full_papers/Beaver.pdf)（只有论文，没有开源代码）
- seaweedfs（相对可靠的开源方案，但是需要自己维护和部署【搞过 Ceph 的都知道】
- 公有云S3 （大量请求带来巨大的费用）

# 第一期方案（借鉴 haystack 的聚合格式，依赖其他 s3 的可靠性）

## 小文件聚合方法

整体思路都是打包小文件，进行整体上传，
打包格式如下

> magic_header 类似 superblock.

### 索引文件

```rust
index file 格式
------------------------------------------------
magic_header（16 bytes | padding to 4k）        ｜ 
------------------------------------------------
index_item 1(32 bytes) | index_item 2(32 bytes) ......
------------------------------------------------

/// IndexMagicHeader will be serialized with bincode and save to file header in every index file, which is used to
/// identification this is an index file, this struct SHOULD NOT BE MODIFIED!!!
#[derive(Serialize, Deserialize, Debug)]
pub struct IndexMagicHeader {
    /// index_header_magic should always be _INDEX_HEADER_MAGIC
    index_header_magic: u64,
    /// stack_id is used to identify which data or meta are associated with this file
    pub stack_id: u64,
}

/// IndexRecord carries cookie, offset_data, size_data, offset_meta, size_meta of the data
/// # Note
/// Every index item will be like this: `| cookie: u32 | offset_data: u64 | size_data: u64 | offset_meta: u64 | size_meta: u32 | (30 bytes)`
#[derive(Serialize, Deserialize, Debug)]
pub struct IndexRecord {
    /// cookie is a random u32 that forbid user to guess the offset, duplicate in DataRecordHeader
    pub cookie: u32,
    /// offset_data is offset of corresponding data in data file
    pub offset_data: u64,
    /// size_data is size of corresponding data in data file 
    pub size_data: u32,
    /// offset_meta is offset of corresponding meta in meta file
    pub offset_meta: u64,
    /// size_meta is size of corresponding meta in meta file
    pub size_meta: u32,
}

```

### 数据文件

```rust
index file 格式
------------------------------------------------
magic_header（16 bytes | padding to 4k)         ｜ 
------------------------------------------------
data_header_0 (20 bytes) | data | padding to 4k |
------------------------------------------------
................................................|
-------------------------------------------------
data_header_n (20 bytes) | data | padding to 4k |
------------------------------------------------

/// DataRecordHeader carries cookie, size and crc info of this data record
/// # Note
/// Every data item start with this DataRecordHeader like this:
/// `| data_magic_record_start: u32 | cookie: u32 | size: u32 | crc: u32 | data_magic_record_end: u32 | (20 bytes)`
#[derive(Serialize, Deserialize, Debug, Default)]
pub struct DataRecordHeader {
    /// data_magic_record_start is used to recognize this is data_record_header start, which is always _DATA_RECORD_HEADER_MAGIC_START
    data_magic_record_start: u32,
    /// cookie is a random u32 that forbid user to guess the offset.
    pub cookie: u32,
    /// size of data
    pub size: u32,
    /// crc of data
    pub crc: u32,
    /// data_magic_record_end is used to recognize this is data_record_end start, which is always _DATA_RECORD_HEADER_MAGIC_END
    data_magic_record_end: u32,
}


/// DataRecord is a dummy struct not on disk, records arrange like this:
/// | header (20 bytes) | data | padding | <- this item padding to 4K
#[derive(Debug)]
pub struct DataRecord {
    /// header is DataRecordHeader, hold some metadata.
    pub header: DataRecordHeader,
    /// data is the true user data.
    pub data: Vec<u8>,
    /// padding is all /0
    pub padding: Vec<u8>,
}

```

### 元信息文件格式

```rust
---------------------------------
magic_header \n             ｜ 
---------------------------------
{item} \n {item} \n         |
-------------------------------
/// MetaRecord carries create_time, offset_data, size_data, cookie, filename and extra_info of data
/// # Note
/// MetaRecord will be marshaled to json
#[derive(Serialize, Deserialize, Debug)]
pub struct MetaRecord {
    create_time: u64,
    offset_data: u64,
    size_data: u32,
    cookie: u32,
    filename: String,
    extra: Vec<u8>,
}
```

## SDK

```
impl Handler{
    fn open_reader(path: &str) -> BSReader;
    fn open_writer(path: &str) -> BSWriter;
    .....
}
```

每 put 一个文件就会返回一个唯一的 ID，类似：`107,10003cc6c041`

## BIN 

```
bst stat s3://bucket/dasdasd.bs/
bst ls s3://bucket/dasdasd.bs/
bst get --index-id `107,10003cc6c041` --path s3://bucket/dasdasd.bs/ --output /dev/stdout ...
```

## 小文件访问方式

- index 解析完成之后可以顺序读数据，随机 range_get，可以对数据进行读取。
- 使用 `107,10003cc6c041` 来读取数据


## 特别之处：
- 索引交给了用户自己去做，也许可以被忽略（数据集几千万个文件，用户可能真的不在乎哪个文件）
- s3://bucket/https://mit-spider/{500bytes}/124.txt => s3://bucket/path/1.{data,idx,meta}


## 缺点：
- 数据集欠缺治理和加速读取的功能