# MOST 语言包

为《Мир кораблей》的 MOST 模组管理器提供界面和模组说明翻译。

## 下载与安装

1. 打开[语言包清单](metadata/l10n.json)，找到目标语言。确认 `l10n_app.supported_most_version` 与已安装的 MOST 版本一致。
2. 分别从同一语言的 `l10n_app.path` 和 `l10n_mods.path` 下载界面包和模组说明包。
3. 退出 MOST，备份安装目录中的原文件。将两个压缩包解压至 MOST 安装目录，保留目录结构并替换同名文件。
4. 启动 MOST，在设置中选择目标语言。

每次只能安装一种目标语言。俄语选项仍然可用。MOST 更新后，请先检查语言包兼容版本。

## 集成

[JSON 清单](https://raw.githubusercontent.com/LocalizedKorabli/most-korabli-l10n/main/metadata/l10n.json)按语言列出可用下载。使用 `id` 匹配语言，分别比较 `l10n_app.version` 和 `l10n_mods.version` 判断是否需要更新。

## 许可

[CC BY-NC-SA 4.0](LICENSE)
