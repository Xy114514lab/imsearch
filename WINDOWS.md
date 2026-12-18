# imsearch Windows Native Build (v3.0.2)

基于上游 [lolishinshi/imsearch](https://github.com/lolishinshi/imsearch) (`v3.0.2`) 的 **Windows x86_64 原生编译适配版**（无需 Docker / WSL）。

## 直接使用（推荐）

前往 [Releases](../../releases) 下载 `imsearch-v3.0.2-windows-x86_64.zip`，解压后即可直接运行 `imsearch.exe`（已内置全部 UCRT64 / OpenCV / BLAS / LAPACK 运行时 DLL）：

```powershell
.\imsearch.exe --version
.\imsearch.exe --help
```

## Windows 适配改动说明

1. **`src/ivf/invlists/ondisk_invlists.rs`**：新增 `#[cfg(windows)]` 跨平台 `read_exact_at` 实现（基于 `std::os::windows::fs::FileExt::seek_read`），替代原先仅限 Unix 的 `std::os::unix::fs::FileExt::read_exact_at`。
2. **`Cargo.toml` & `orb-slam3-sys/Cargo.toml` & `orb-slam3-sys/build.rs`**：将 `opencv` crate 升级至 `0.102.0`，适配 OpenCV 4.13+ 头文件，并同步更新 `OCVRS_FFI_EXPORT_SUFFIX`。
3. **Faiss (MinGW-w64 适配)**：编译 `faiss-sys`（`Aloxaf/faiss-rs` `imsearch` 分支）时在 MinGW-w64 64 位下需应用完整补丁 [patches/faiss-mingw64.patch](patches/faiss-mingw64.patch)：
   - `faiss/impl/FaissAssert.h`：`FAISS_THROW_FMT` 宏中使用 `, ##__VA_ARGS__` 兼容零可变参数调用。
   - `faiss/utils/distances_simd.cpp`：指针地址对齐检查中的 `(long)` 改为 `(intptr_t)`。

## 从源码编译（MSYS2 UCRT64）

```bash
pacman -S --needed mingw-w64-ucrt-x86_64-gcc mingw-w64-ucrt-x86_64-clang \
  mingw-w64-ucrt-x86_64-lld mingw-w64-ucrt-x86_64-cmake mingw-w64-ucrt-x86_64-ninja \
  mingw-w64-ucrt-x86_64-pkgconf mingw-w64-ucrt-x86_64-opencv \
  mingw-w64-ucrt-x86_64-lapack mingw-w64-ucrt-x86_64-rust
```

配置 `LIBCLANG_PATH`、`CMAKE_GENERATOR=Ninja` 及 `VERGEN_GIT_SHA` 后执行 `cargo build --release`。
