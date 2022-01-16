本仓库设置了自动版本发布功能，所有的版本发布实现了自动化发布。目前尚未支持预先发布功能，未来会支持。
# 发布流程

1. 提交PR，PR标题需要是conventional commit标准
2. 合入main 分支
3. Github Action执行， 创建新的release， 新的tag，changelogs
4. 发布NPM package