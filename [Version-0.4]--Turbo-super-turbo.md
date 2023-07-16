- uouring [https://rustmagazine.github.io/rust_magazine_2021/chapter_2/io_uring_intro.html](https://rustmagazine.github.io/rust_magazine_2021/chapter_2/io_uring_intro.html)
- directio [https://github.com/rigma/directio-rs](https://github.com/rigma/directio-rs)
- libaio [https://github.com/jsgf/libaio-rust/blob/master/src/directio.rs](https://github.com/jsgf/libaio-rust/blob/master/src/directio.rs)
- unsafe [https://doc.rust-lang.org/book/ch19-01-unsafe-rust.html](https://doc.rust-lang.org/book/ch19-01-unsafe-rust.html)

```rust
fn read_magic_header(file: &File) -> Result<BtrfsSuperblock> {
    let mut imh: IndexMagicHeader = unsafe { std::mem::zeroed() };
    let imh_size = std::mem::size_of::<IndexMagicHeader>();
    let slice;
    unsafe {
        slice = slice::from_raw_parts_mut(&mut imh as *mut _ as *mut u8, imh_size);
    }
    file.read_exact_at(slice, 0)?;
    if imh.index_header_magic != _INDEX_HEADER_MAGIC {
        panic!("index magic is wrong");
    }

    Ok(imh)
}
```