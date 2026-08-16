# Bug reproduction

## Bug

上游请求取消后网关仍记录成功并消耗配额。

## Trigger

在项目根目录执行：

```bash
go test ./internal/application -run ^TestCanceledProxyDoesNotRecordSuccess$ -count=1
```

## Error

目标测试失败；Bugfix 基线连续运行 20 次均失败，Gold 修复后连续 20 次通过。
