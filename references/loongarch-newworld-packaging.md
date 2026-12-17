# LoongArch 新世界应用打包

在 LoongArch（`loong64`）上为**新世界**（new world）应用制作玲珑包的流程。不确定输入属于哪个世界时，先看
[LoongArch 新旧世界兼容](loongarch-world-compat.md)里的判别方法。

## 适用对象

- 能拿到源码的项目（`github.com/linuxdeepin` 等）：在新世界 base 里从源码构建
- 新世界的二进制或 deb（解释器为 `/lib64/ld-linux-loongarch-lp64d.so.1`）

开源软件一律按新世界打包。只有厂商未重新编译的闭源旧世界二进制才走
[旧世界打包](loongarch-oldworld-packaging.md)。

## base 和 runtime

| 组件 | 取值 | 说明 |
|---|---|---|
| base | `org.deepin.base/25.2.2` 或 `org.deepin.base/25.2.3` | glibc 2.38，deepin 25 |
| runtime（Qt6 / DTK6） | `org.deepin.runtime.dtk/6.7.0` | |
| runtime（Qt6 WebEngine） | `org.deepin.runtime.webengine/6.7.0` | |

只依赖 base 已有组件时可以不写 `runtime`。

**版本号以仓库为准，不要照抄。** 动手前先查：

```bash
ll-cli search org.deepin.base
ll-cli search org.deepin.runtime.dtk
```

在 `linglong.yaml` 里写三位版本（如 `25.2.2`），构建时自动匹配该系列的最新一版。
本 skill 其它文档和脚本里出现的 `25.2.x` 系列 runtime 版本号可能已过时，以查询结果为准。

base 已自带 `gcc`、`g++`、`cmake`、`make`；Qt/DTK 开发包由 runtime 提供（挂载在 `/runtime`），
两者都不要重复写进 `build_depends`。

## 流程

```bash
mkdir myapp && cd myapp
ll-builder create org.example.myapp        # 生成 org.example.myapp/linglong.yaml
cd org.example.myapp
$EDITOR linglong.yaml                      # 按下面的写法修改
ll-builder build                           # 构建并提交到本地仓库
ll-builder run /bin/bash                   # 进入容器检查（可选）
ll-builder export                          # 导出 uab
ll-cli install ./org.example.myapp_1.0.0.0_loong64_binary.uab
ll-cli run org.example.myapp
```

`ll-builder create` 只生成一个 `linglong.yaml`，默认 `base` 为 `org.deepin.base/25.2.1`。
源码由 `sources` 段拉取到工程目录下的 `linglong/sources/`。

### 清理

构建会在工程目录下生成 `linglong/cache/`、`linglong/output/` 等中间产物，使用如下命令清除：

```
ll-builder clean
```

从本地仓库删除已构建的包。`remove` 的参数必须是 `ll-builder list` 输出的**完整引用**，
只写 `id/version` 会报 `regexp mismatched`：

```bash
ll-builder list                                              # 查看完整引用
ll-builder remove main:org.example.myapp/1.0.0.0/loong64     # 原样粘贴
```

## linglong.yaml 写法

```yaml
version: "1"

package:
  id: org.example.myapp
  name: myapp
  version: 1.0.0.0            # 必须四段
  kind: app
  description: |
    一句话描述。
  architecture: loong64

base: org.deepin.base/25.2.2
runtime: org.deepin.runtime.dtk/6.7.0

sources:
  - kind: git
    url: https://github.com/linuxdeepin/myapp.git
    version: master
    commit: <commit hash>

command:
  - /opt/apps/org.example.myapp/files/bin/myapp

build: |
  cd /project/linglong/sources/myapp.git
  mkdir build && cd build
  cmake .. \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_INSTALL_PREFIX=${PREFIX} \
    -DCMAKE_INSTALL_LIBDIR=lib/${TRIPLET} \
    -DCMAKE_PREFIX_PATH="${PREFIX};/runtime"
  make -j$(nproc)
  make install

buildext:
  apt:
    build_depends: []         # 仅构建期需要的 -dev 包
    depends: []               # base 和 runtime 都没有的运行库
```

上面的 `base`/`runtime` 组合与参数写法取自已安装的 deepin 应用（如 `org.deepin.reader`）的 `linglong.yaml`，
流程命令和 `ll-builder` 的行为已在本机验证；完整示例本身未针对具体项目从头构建过，
字段含义和依赖分类规则参照 [project-build-workflow.md](project-build-workflow.md) 与官方构建配置说明。

要点：

- `architecture` 写 `loong64`
- 所有产物安装到 `${PREFIX}`，运行时对应 `/opt/apps/<id>/files`
- `command` 用列表写法，即使只有一项
- `${TRIPLET}` 为 `loongarch64-linux-gnu`
- 用了 runtime 的 Qt 时，给 cmake 传 `-DCMAKE_PREFIX_PATH="${PREFIX};/runtime"`，
  避免 apt 的 Qt 与 runtime 的 Qt 混用

### 依赖分类

| 依赖 | 写到哪 |
|---|---|
| base 或 runtime 已提供的运行库 | 不写 |
| 仅编译期需要（`*-dev`、构建工具） | `build_depends` |
| base 和 runtime 都没有的运行库 | `depends` |

`depends` 里的包在构建后安装，只把 `bin/`、`sbin/`、`lib/` 合并进产物，**`share/` 不会被合并**；
需要随包分发的数据文件要在 `build` 里手动复制到 `${PREFIX}/share`。

判断某个包是否已由 base/runtime 提供，查 [runtime.md](runtime.md)，或在容器里执行：

```bash
# base 的包列表
cat /var/lib/dpkg/status | grep '^Package: ' | sort | awk '{print $2}'
# runtime 的包列表
cat /runtime/packages.list | awk '{print $2}'
```

## 常见问题

| 现象 | 原因 | 处理 |
|---|---|---|
| 构建时找不到 Qt 头文件 | 没写 `runtime`，或 cmake 没探测 `/runtime` | 补 `runtime`，传 `CMAKE_PREFIX_PATH` |
| 链接通过但运行时符号错误 | apt 的 Qt 与 runtime 的 Qt 混用 | 同上；不要把 `qt6-*-dev` 写进 `build_depends` |
| 启动器里没有图标 / desktop 文件 | 没装到 `${PREFIX}/share/applications`、`${PREFIX}/share/icons` | 修正安装路径 |
| `version` 校验失败 | 不是四段版本号 | 改成 `a.b.c.d` |
