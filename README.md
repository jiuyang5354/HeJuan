# 合卷 · HeJuan

**分卷解压，拖一卷就好。** 在 Windows 上把 `.002` 拖进合卷，它会找齐同一文件夹里的其他分卷，从第一卷开始解压。原始分卷留在原处。

**[下载合卷 1.1 · Windows x64](https://github.com/jiuyang5354/HeJuan/releases/download/v1.1/HeJuan-1.1-win-x64.exe)**　·　[下载 60 秒宣传片](https://github.com/jiuyang5354/HeJuan/releases/download/v1.1/HeJuan-1.1.mp4)　·　[全部版本](https://github.com/jiuyang5354/HeJuan/releases)　·　[反馈问题](https://github.com/jiuyang5354/HeJuan/issues)

[![三个分卷自动找齐，解压成一个文件夹。点击下载合卷宣传片](assets/cover.jpg)](https://github.com/jiuyang5354/HeJuan/releases/download/v1.1/HeJuan-1.1.mp4)

## 第一次使用

1. 下载 **HeJuan-1.1-win-x64.exe**，放在方便找到的位置，双击运行。软件免安装，已内置解压组件。
2. 把同一组分卷放在一个文件夹里，保留原来的文件名。
3. 拖入其中一卷，或点击「选择分卷」。默认在压缩包旁生成文件夹，同名目录会自动编号。

例如，`旅行日记.zip.001`、`旅行日记.zip.002` 和 `旅行日记.zip.003` 放在一起时，只需拖入 `旅行日记.zip.002`，就能得到 `旅行日记` 文件夹。

## 选哪种方式

| 你想做什么 | 在合卷里怎么做 |
| --- | --- |
| 解压一组文件 | 拖入任意一卷，缺卷时按提示补齐 |
| 处理文件夹里已有的压缩包 | 点「扫描文件夹一次」，或把文件夹拖进窗口 |
| 下载完成后自动解压 | 点「目录监控」→「选择目录」→「开始监控」 |

目录监控只看所选文件夹的当前层级。首次开启会跳过已有文件，以后处理新建或更新的文件。默认只处理分卷，也可以选择全部压缩包。监控期间关闭窗口会收进系统托盘，右键托盘图标可退出。

> **迅雷还在下载？** 看到 `.xltd` 或 `.xltd.cfg` 时，先等迅雷下载完成。保留临时文件的后缀，分卷齐全后合卷会继续处理。

## 常见分卷

| 类型 | 放在一起的文件 |
| --- | --- |
| ZIP 分卷 | `.zip.001`、`.zip.002`、… |
| 7Z 分卷 | `.7z.001`、`.7z.002`、… |
| RAR 分卷 | `.part1.rar`、`.part2.rar`、… |
| 分割式 ZIP | `.z01`、`.z02`、… 和配套的 `.zip` |

## 下载与校验

合卷在本机处理文件。本版程序未进行数字签名，Windows 可能显示“未知发布者”。下载后可在文件所在目录打开 PowerShell，运行下面的命令，将结果与[发布页的校验文件](https://github.com/jiuyang5354/HeJuan/releases/download/v1.1/SHA256SUMS.txt)对照。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\HeJuan-1.1-win-x64.exe
```

## 第三方组件

合卷内置 [7-Zip](https://www.7-zip.org/) 26.06 的 `7z.exe` 和 `7z.dll`。7-Zip © 1999–2026 Igor Pavlov，主要采用 GNU LGPL 2.1 或更高版本，部分代码适用 BSD 许可或 unRAR 限制。详见[随附的许可全文](licenses/7-Zip.txt)、[7-Zip 26.06 源码](https://github.com/ip7z/7zip/releases/tag/26.06)和[官方源码下载页](https://www.7-zip.org/download.html)。

本仓库提供合卷的使用说明、版本下载和问题反馈。合卷应用源码未公开。
