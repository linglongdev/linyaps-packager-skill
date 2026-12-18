# LoongArch 旧世界应用打包

在 LoongArch（`loong64`）上为**旧世界**（old world）应用制作玲珑包的流程。不确定输入属于哪个世界时，先看
[LoongArch 新旧世界兼容](loongarch-world-compat.md)里的判别方法。

## 适用对象

只有一种情况：**厂商只提供了旧世界二进制或 deb**（解释器为 `/lib64/ld.so.1`，要求 `GLIBC_2.27`/`GLIBC_2.28`），
拿不到源码、无法重新编译。典型例子是腾讯微信、QQ、WPS 的龙芯版本。

这类包的做法是**原样搬运**：把 deb 里的文件放进玲珑包，不做任何编译或改写。

能拿到源码的软件一律走[新世界打包](loongarch-newworld-packaging.md)。

## base 和 runtime

| 组件 | 取值 | 说明 |
|---|---|---|
| base | `org.deepin.foundation/20.0.0` | glibc 2.28，UOS 1070 仓库，**旧世界** |
| runtime | `org.deepin.Runtime/20.0.0` | Qt5 + DTK5，基于 foundation |

**不能用 `org.deepin.base`。** 旧世界二进制依赖 `GLIBC_2.27` 符号版本，新世界 glibc 不提供，
换 base 后在动态链接阶段就会失败。

应用不依赖 Qt 时可以不写 `runtime`。`ll-builder create` 等模板默认给出的 `org.deepin.base/25.2.x` 必须改掉。

## 流程

```bash
mkdir myapp && cd myapp
ll-builder create org.example.myapp        # 生成 org.example.myapp/linglong.yaml
cd org.example.myapp
mkdir -p linglong/sources
cp /path/to/vendor_1.0_loongarch64.deb linglong/sources/    # 放入 deb
$EDITOR linglong.yaml                      # 按下面的写法修改
ll-builder build --skip-fetch-source       # 构建并提交到本地仓库
ll-builder export                          # 导出 uab
ll-cli install ./org.example.myapp_1.0.0.0_loong64_binary.uab
ll-cli run org.example.myapp
```

`ll-builder create` 只生成一个 `linglong.yaml`，默认 `base` 为 `org.deepin.base/25.2.1`，**必须改掉**。
使用 `--skip-fetch-source`：deb 已经在 `sources/` 里，不需要再拉取。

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

已安装到系统的验证包用 `ll-cli uninstall org.example.myapp` 移除。

## linglong.yaml 写法

以转换一个把程序装在 `/opt/myapp` 的 deb 为例：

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

base: org.deepin.foundation/20.0.0
runtime: org.deepin.Runtime/20.0.0       # 不依赖 Qt 时删除

command: [myapp]

build: |
  set -e
  SRC=/project/linglong/sources/myapp-extract
  mkdir -p "${SRC}"
  dpkg-deb -x /project/linglong/sources/vendor.deb "${SRC}"

  # 1) 程序本体
  mkdir -p "${PREFIX}/myapp"
  cp -a "${SRC}/opt/myapp/." "${PREFIX}/myapp/"

  # 2) 启动脚本
  mkdir -p "${PREFIX}/bin"
  printf '%s\n' '#!/bin/bash' \
                'APP_DIR="/opt/apps/${LINGLONG_APPID}/files"' \
                'exec "${APP_DIR}/myapp/myapp" "$@"' > "${PREFIX}/bin/myapp"
  chmod 755 "${PREFIX}/bin/myapp"

  # 3) desktop 文件
  mkdir -p "${PREFIX}/share/applications"
  DESKTOP="${PREFIX}/share/applications/${LINGLONG_APPID}.linyaps.desktop"
  cp -a "${SRC}/usr/share/applications/myapp.desktop" "${DESKTOP}"
  sed -i "s#^Exec=.*#Exec=myapp %U#" "${DESKTOP}"
  sed -i "s#^Icon=.*#Icon=${LINGLONG_APPID}#" "${DESKTOP}"

  # 4) 图标
  for src in $(find "${SRC}/usr/share/icons" -type f -name 'myapp.png'); do
      size=$(basename "$(dirname "$(dirname "${src}")")")
      mkdir -p "${PREFIX}/share/icons/hicolor/${size}/apps"
      cp -a "${src}" "${PREFIX}/share/icons/hicolor/${size}/apps/${LINGLONG_APPID}.png"
  done

buildext:
  apt:
    build_depends: []
    depends: []
```

上面这个示例已在 `org.deepin.foundation/20.0.0` + `org.deepin.Runtime/20.0.0` 上实际构建、安装并通过
`ll-cli run` 验证过：产物为 `bin/myapp`、`myapp/myapp`、`share/applications/<id>.linyaps.desktop`，
沙箱内解释器为旧世界的 `/lib/loongarch64-linux-gnu/ld-2.28.so`。

要点：

- 产物在包内的位置要与 deb 里保持**相同的相对关系**（程序、资源、私有库之间常通过相对路径互相引用），
  不要拆开重排
- deb 里程序自带的私有库随程序一起搬运，不要去 base 里找同名库替换
- `Exec` 与 `command` 保持一致；`Icon` 改成应用 ID，避免与其它包冲突
- 图标那段循环只处理 `share/icons/hicolor/<尺寸>/apps/*.png` 这一种布局，且要求文件名与包名相同。
  deb 的图标不在标准位置或用 svg 时，手动放到 `${PREFIX}/share/icons/hicolor/<尺寸>/apps/<id>.png`
- `build_depends` / `depends` 通常留空：旧世界应用的依赖要么自带，要么 foundation / Runtime 已经提供

### 缺少运行库时

应用启动报 `cannot open shared object file`，说明 base 和 runtime 都没有它。处理顺序：

1. 从**同一个旧世界发行版**（UOS 1070 / `eagle`）取该库，放进 `${PREFIX}/lib/loongarch64-linux-gnu/`
2. 优先把依赖的库直接搬进包里，不要混入新世界的库

构建环境的 apt 源是 `pools.uniontech.com/desktop-professional eagle`（旧世界），
`buildext.apt.depends` 拉到的也是旧世界的包，可以安全使用。

## 运行期要求

打出来的包本身不需要为兼容做任何改动。但它运行在**新世界**系统上时，宿主机必须有旧世界系统调用兼容层：

```bash
sudo apt install liblol-dkms -y
sudo modprobe la_ow_syscall
```

没有这一步，应用启动即崩溃（`sigaction N: Invalid argument (22)`，退出码 133）。
在打包说明里提示用户。

**构建机做 `ll-builder run` 兼容性测试前，先确认模块已加载**，否则会误判为打包失败：

```bash
lsmod | grep la_ow_syscall || echo "未加载: sudo modprobe la_ow_syscall"
```

## 不要做的事

| 做法 | 为什么不行 |
|---|---|
| 把 base 改成 `org.deepin.base` | 旧世界二进制要求 `GLIBC_2.27`，新世界 glibc 没有 |
| 把 liblol 的 glibc 打进包或做成 extension | 会与 base 的旧世界库混用而崩溃；兼容应由宿主机的内核模块完成 |
| 往包里放新世界的库 | 新旧世界的结构体布局不同，混用会崩溃 |
| 用 `ll-pica deb convert` 转换后不复核 | 必须显式传 `--base org.deepin.foundation/20.0.0`，并逐项核对 `runtime`、`command`、`build`；通用转换流程见 [pica-convert-workflow.md](pica-convert-workflow.md) |

## 常见问题

| 现象 | 原因 | 处理 |
|---|---|---|
| 启动即崩溃，`sigaction … Invalid argument (22)` | 宿主机未加载 `la_ow_syscall` | 见[运行期要求](#运行期要求) |
| `version 'GLIBC_2.27' not found` | base 用成了 `org.deepin.base` | 改回 `org.deepin.foundation/20.0.0` |
| `cannot open shared object file` | base/runtime 缺运行库 | 见[缺少运行库时](#缺少运行库时) |
| 启动器里没有图标 | deb 的图标不在 `share/icons` 或命名不规则 | 手动放入 `${PREFIX}/share/icons/hicolor/<尺寸>/apps/<id>.png` |
