# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA；不要在当前修复结果源码上期待重新出现修复前失败。生成系统使用的可信验证补丁和完整验证日志仅在本地留存，不提交到结果分支。

## 问题现象

服务起来之后，所有读接口一个都拿不到响应：GET /api/state、/api/alarms、/api/workorders、/api/reports、/api/sweep 全都不返回任何状态码，客户端等到超时；而 GET /healthz 一直是 200，报温、超期上报、失电上报这些写接口也都正常。服务端日志里是一句 panic: interface conversion: interface {} is nil, not *bytes.Buffer。帮我修掉。

这几个读接口的响应体比较大，它们共用一条编码通道；只回一句状态词的那些接口走的是另一条,所以不受影响。现在的表现：

1. 服务刚起来、第一个读请求就出问题，不需要任何前置操作；
2. 重启服务再试，第一个读请求同样出问题——不是跑久了才坏，是一开始就坏；
3. 直接在编码通道上取一次缓冲就会崩，崩的是一次接口转换：拿到的是 nil；
4. 五个读接口全中；
5. /healthz 与所有只回一句状态词的写接口都正常——这一条反而是对的；
6. 探活一直是 200，所以监控上看不出这台服务已经没法读了。

复现：起服务，直接 GET /api/state。

期望行为：
- 第一次取缓冲就必须拿到一个能用的空缓冲，不许崩；
- 连着取十次、并且中途把用过的还回去，每一次都要拿到能用的空缓冲；
- 取到的缓冲必须是空的，不能带着上一次的内容；
- 五个读接口都要正常返回 200 与完整的 JSON；
- 大到不值得回收的缓冲不再放回去这条现有行为不许变；
- /healthz 与写接口的现有行为不许变。

仓库里已有覆盖这个行为的测试。修完请保证 go test -timeout=120s -count=1 ./... 全绿。

## 含 Bug 版本

- 仓库：vance1028/microgrid-03
- 仓库地址：https://github.com/vance1028/microgrid-03.git
- parent SHA：e765b8ab1f5527e8dfc264dc46cf833ef4ccd6b2

## 复现步骤

```bash
git clone -- https://github.com/vance1028/microgrid-03.git bug-repro
cd bug-repro
git checkout --detach e765b8ab1f5527e8dfc264dc46cf833ef4ccd6b2
go test ./internal/api/ -run TestEncode -count=1 -v
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/api/ -run TestEncode -count=1 -v
=== RUN   TestEncodeTakesABufferOnTheVeryFirstAsk
--- FAIL: TestEncodeTakesABufferOnTheVeryFirstAsk (0.00s)
panic: interface conversion: interface {} is nil, not *bytes.Buffer [recovered, repanicked]

goroutine 21 [running]:
testing.tRunner.func1.2({0x687940, 0x25171bda4ff0})
	/usr/local/go/src/testing/testing.go:1974 +0x232
testing.tRunner.func1()
	/usr/local/go/src/testing/testing.go:1977 +0x349
panic({0x687940?, 0x25171bda4ff0?})
	/usr/local/go/src/runtime/panic.go:860 +0x13a
microgrid-duty/internal/api.takeBuffer()
	/app/internal/api/encode.go:19 +0x53
microgrid-duty/internal/api.TestEncodeTakesABufferOnTheVeryFirstAsk(0x25171bde4488)
	/app/internal/api/encode_behavior_test.go:18 +0x1c
testing.tRunner(0x25171bde4488, 0x6ebbb0)
	/usr/local/go/src/testing/testing.go:2036 +0xea
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:2101 +0x4c5
FAIL	microgrid-duty/internal/api	0.004s
FAIL

```

stderr：

```text
warning: internal/api/encode_behavior_test.go has type 100755, expected 100644
warning: internal/api/encode_behavior_test.go has type 100755, expected 100644

```

### linux/arm64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/api/ -run TestEncode -count=1 -v
=== RUN   TestEncodeTakesABufferOnTheVeryFirstAsk
--- FAIL: TestEncodeTakesABufferOnTheVeryFirstAsk (0.00s)
panic: interface conversion: interface {} is nil, not *bytes.Buffer [recovered, repanicked]

goroutine 50 [running]:
testing.tRunner.func1.2({0x253660, 0x1c9cefc0c300})
	/usr/local/go/src/testing/testing.go:1974 +0x1a0
testing.tRunner.func1()
	/usr/local/go/src/testing/testing.go:1977 +0x318
panic({0x253660?, 0x1c9cefc0c300?})
	/usr/local/go/src/runtime/panic.go:860 +0x12c
microgrid-duty/internal/api.takeBuffer()
	/app/internal/api/encode.go:19 +0x64
microgrid-duty/internal/api.TestEncodeTakesABufferOnTheVeryFirstAsk(0x1c9cefc10248)
	/app/internal/api/encode_behavior_test.go:18 +0x20
testing.tRunner(0x1c9cefc10248, 0x2b7550)
	/usr/local/go/src/testing/testing.go:2036 +0xc4
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:2101 +0x3a8
FAIL	microgrid-duty/internal/api	0.294s
FAIL

```

stderr：

```text
warning: internal/api/encode_behavior_test.go has type 100755, expected 100644
warning: internal/api/encode_behavior_test.go has type 100755, expected 100644

```

## 通过条件

通过标准：
1. 定向复现命令在修复后全部通过：go test ./internal/api/ -run TestEncode -count=1 -v
2. 全量回归通过：go test -timeout=120s -count=1 ./...（本仓库全量可跑，未做范围收敛）
3. go build ./...、go vet ./... 与 gofmt -l . 均干净
4. 仓库自带的 Dockerfile 仍可 docker build 成功，容器起来后 GET /healthz 返回 200；docker build --target verify 在修复后的分支上通过
5. 断言的是公开行为：第一次取缓冲就能用、连取十次都能用、取到的缓冲是空的、五个读接口都返回 200 与可解析的 JSON、以及过大的缓冲不再放回这条现有行为
6. 不得通过修改或跳过测试、放宽断言使结果变绿
7. 不得靠在取缓冲处 recover 把 panic 吞掉、或在崩之后退化成每次新建来掩盖：用例断言的是取到的缓冲本身可用，并且回收路径仍然生效
8. 不得绕开这条编码通道改成各路由自己直接编码：用例直接调用这条通道
