# Bug reproduction

## Bug

策略热更新事件重放会漏掉生效终态，旧桶一直不失效。

## Trigger

在项目根目录执行：

```bash
go test ./internal/application -run ^TestPolicyUpdateInvalidatesBuckets$ -count=1
```

## Error

目标测试失败；Bugfix 基线连续运行 20 次均失败，Gold 修复后连续 20 次通过。
