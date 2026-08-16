# Bug reproduction

## Bug

策略查询会跨上游返回其他作用域的桶数据，客户端身份隔离失效。

## Trigger

在项目根目录执行：

```bash
go test ./internal/application -run ^TestUntrustedForwardedForCannotBypass$ -count=1
```

## Error

目标测试失败；Bugfix 基线连续运行 20 次均失败，Gold 修复后连续 20 次通过。
