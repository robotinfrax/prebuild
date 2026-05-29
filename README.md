# prebuild

预编译二进制依赖的通用分发仓。

仓库本身仅托管元数据（本 README + LICENSE）。
实际的二进制制品以 [GitHub Releases](https://github.com/robotinfrax/prebuild/releases) 形式分发，任何人无需鉴权即可下载。

## 制品命名约定

所有 release asset 遵循 `<name>-<triple>[-<variant>].tar.gz`：

| 字段 | 说明 | 示例 |
|---|---|---|
| `<name>` | 上游库名（或子组件） | `sysroot-ubuntu22.04-build_essential` / `fastrtps` / `libtinyxml2` |
| `<triple>` | 目标平台 GNU triple | `x86_64-linux-gnu` / `aarch64-linux-gnu` / `arm-linux-gnueabihf` |
| `<variant>` | 可选构建变体（如 Debug/Release） | `Debug` |

完整例：
- `sysroot-ubuntu22.04-build_essential-x86_64-linux-gnu.tar.gz`
- `fastrtps-x86_64-linux-gnu-Debug.tar.gz`
- `libtinyxml2-aarch64-linux-gnu.tar.gz`

## Release 版本规则

Tag 采用语义化版本 `v<MAJOR>.<MINOR>.<PATCH>`。同一 tag 下聚合多平台、多变体的全部 asset。

升级既有库（例如 Fast-DDS 版本提升），增加 MINOR 位；新增平台或仅修复打包脚本，增加 PATCH 位；命名/路径不兼容变更，增加 MAJOR 位。

## 匿名下载

```bash
curl -LO https://github.com/robotinfrax/prebuild/releases/download/v<version>/<name>-<triple>.tar.gz
```

或在 Python 中：

```python
import urllib.request
url = "https://github.com/robotinfrax/prebuild/releases/download/v1.4.0/fastrtps-x86_64-linux-gnu-Debug.tar.gz"
urllib.request.urlretrieve(url, "fastrtps.tar.gz")
```

## 发布新 release

```bash
# 1. 准备制品（命名遵循上述约定）
ls dist/
# fastrtps-x86_64-linux-gnu-Debug.tar.gz
# sysroot-ubuntu22.04-build_essential-x86_64-linux-gnu.tar.gz

# 2. 计算 sha256（供下游 manifest 校验）
sha256sum dist/*.tar.gz

# 3. 创建 release 并上传 asset
gh release create v1.5.0 \
  --repo robotinfrax/prebuild \
  --title "v1.5.0" \
  --notes "Fast-DDS 2.6.11 / 新增 RISC-V triple" \
  dist/*.tar.gz
```

## License

本仓元数据采用 Apache-2.0。Release 中各制品内含的二进制按各自上游 license（见每个 release 的 notes）。
