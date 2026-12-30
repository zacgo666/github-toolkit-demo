# github-toolkit-demo

《不会代码也能用 GitHub：跑通 30 个开源神器》课程配套演示仓库。

这个仓库只有两个目的：

1. 证明「不写一行代码，也能在 GitHub 上做出一个能访问的网页」是可行的；
2. 给学员一个可以照着复制的完整样本 —— 仓库结构、README 写法、Pages 上线流程。

## 目录结构

```
.
├── index.html      演示页面的唯一文件，纯静态
├── tools.md        30 个开源工具清单（按用途分类）
└── README.md       本文件
```

## 上线步骤

1. 仓库 Settings → Pages
2. Source 选 `Deploy from a branch`
3. Branch 选 `main`，目录选 `/ (root)`，保存
4. 等一到两分钟，页面顶部会出现访问地址

## 已验证结果

- 个人主页仓库 `zacgo666.github.io` 已上线：https://zacgo666.github.io/
- 本仓库提供可复制的源文件，把 `index.html` 放进任意仓库根目录即可同样上线

## 说明

- 本仓库内容为课程原创，工具清单为公开项目的索引与用途说明，不包含任何第三方代码副本。
- 页面不使用任何外部脚本，不含任何跟踪代码。

## 授权

MIT
