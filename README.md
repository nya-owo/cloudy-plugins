# Cloudy 插件目录

[Cloudy](https://github.com/nya-owo/cloudy) 的音源插件目录。以后 Cloudy 的「设置 › 插件」会从这里列出可以安装的插件。

在那之前，也可以在 Cloudy 的「设置 › 插件 › 添加插件…」里填插件的 GitHub 仓库地址来安装。

## 收录的插件

每个插件对应 [`plugins/`](plugins) 下的一个文件。

| 插件 | 仓库 |
|---|---|
| 网易云音乐（官方） | [nya-owo/cloudy-netease](https://github.com/nya-owo/cloudy-netease) |
| 哔哩哔哩音乐 | [ysq-06/cloudy-upstream-plugin-bilibili](https://github.com/ysq-06/cloudy-upstream-plugin-bilibili) |

## 提交你的插件

1. 按[插件制作规范](https://github.com/nya-owo/cloudy-netease/blob/main/docs/plugins.zh-CN.md)做好插件，在你的公开 GitHub 仓库里发布一个 release。release 里放一个 zip，zip 的最外层（或唯一的文件夹）里要有 `plugin.json` 和它 `main` 指定的 JS 文件。不放 zip 时，用 release 的源码。
2. Fork 本仓库，在 `plugins/` 下新建 `<插件 id>.json`：

   ```json
   {
     "id": "example",
     "name": "示例音源",
     "description": "一句话说明这个插件能做什么。",
     "author": "你的 GitHub 用户名",
     "repo": "你的用户名/你的插件仓库"
   }
   ```

3. 提交 Pull Request，并在上面的表格里加一行。CI 会下载你的最新 release，按 Cloudy 安装插件的方式检查一遍。检查通过后，维护者看过就会合并。

| 字段 | 说明 |
|---|---|
| `id` | 和插件 `plugin.json` 里的 `id` 一致，也是文件名。只能用小写字母、数字、`.`、`-`、`_`，以字母或数字开头 |
| `name` | 显示的名字，40 个字符以内 |
| `description` | 一句话简介，120 个字符以内 |
| `author` | 作者 |
| `repo` | GitHub 仓库，写成 `owner/name` |

版本号不用写在这里：Cloudy 会直接看仓库的最新 release，你以后发新版本也不用再来提 PR。

## 收录要求

- 插件开源，仓库公开。
- 不含恶意代码，`permissions.network` 只申请真正要访问的域名。
- 一个仓库只对应一个条目，`id` 不能和已收录的插件重复。
- 修改或删除别人的条目，需要征得原作者同意。
- 仓库删除、长期无法安装或出现问题的插件，可能会被移出目录。

收录只代表插件能正常安装，不代表维护者审核过它的代码。第三方插件请自行判断是否安装。

## 给 Cloudy 读的索引

合并到 `main` 后，CI 会把所有条目汇总成 `index.json`，发布在固定地址：

```
https://github.com/nya-owo/cloudy-plugins/releases/download/index/index.json
```

## 在本地检查

```bash
python scripts/check.py            # 检查条目，并下载每个插件的最新 release 检查
python scripts/check.py --offline  # 只检查条目本身
```

需要 Python 3.9 及以上，不用装任何依赖。

## 许可证

本仓库以 [MIT 许可证](LICENSE)发布，提交到这里的条目也按 MIT 许可。插件本身的许可证由各自作者决定，比如官方网易云插件是 AGPL-3.0。
