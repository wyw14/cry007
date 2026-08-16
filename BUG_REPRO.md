# Bug reproduction

## Bug

同一客户端并发请求时令牌桶会超额放行并产生多个桶实例。

## Trigger

在项目根目录执行：

```bash
go test ./internal/application -run ^TestConcurrentBucketNeverOverAdmits$ -count=1
```

## Error

目标测试失败；Bugfix 基线连续运行 20 次均失败，Gold 修复后连续 20 次通过。
