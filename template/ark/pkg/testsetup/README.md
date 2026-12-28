# TestSetup

测试工具包，为 GoArk 项目提供统一的测试环境初始化能力。本包自包含实现，不依赖 golib 已删除的 `biz/testkit`。

## 快速开始

```go
package myservice_test

import (
    "os"
    "testing"

    "github.com/morehao/go-ark-template/pkg/testsetup"
)

func TestMain(m *testing.M) {
    testsetup.Initialize(testsetup.AppNameDemo)
    code := m.Run()
    testsetup.Close(testsetup.AppNameDemo)
    os.Exit(code)
}

func TestYourFunction(t *testing.T) {
    ctx := testsetup.NewContext()
    // 测试代码...
}
```

## 核心 API

### 初始化与清理

| 函数 | 说明 |
|------|------|
| `Initialize(appName string)` | 初始化测试环境（并发安全，仅首次生效） |
| `Close(appName string)` | 清理测试资源（`appName` 为空时清理全部） |
| `Init(appName string)` | Initialize 的别名 |
| `Done(appName string)` | Close 的别名 |
| `RegisterApp(appName string, initFunc InitializerFunc)` | 注册应用名到初始化函数的映射（幂等） |

### 应用常量

```go
testsetup.AppNameDemo // "demo"
```

### 测试上下文

```go
ctx := testsetup.NewContext(opts...)
```

`NewContext` 构造一个带测试请求的 `*gin.Context`，自动补 requestID。可选参数：

| 函数 | 说明 |
|------|------|
| `WithContext(ctx)` | 把外层 context 注入测试请求的 `Request.Context()` |

## 架构设计

```
pkg/testsetup/
├── init.go                   # 核心 API 与自包含初始化器实现
├── constant.go               # 应用名称常量
├── base_initializer.go       # 基础初始化器（配置/日志/DB/Redis）
├── initializer_demo.go       # Demo 应用初始化器
└── README.md                 # 文档
```

## 初始化流程

1. 定位配置文件：`backend/apps/{appName}/config/config.yaml`
2. 加载应用配置（log / db_configs / redis_config）
3. 初始化日志
4. 初始化数据库资源（GORM）
5. 初始化 Redis（如果配置）

## 添加新应用

### 1. 创建初始化器

参考 `initializer_demo.go` 创建新应用的初始化器：

```go
// pkg/testsetup/initializer_myapp.go
package testsetup

type myappInitializer struct {
    *baseAppInitializer
}

func newMyappInitializer() (Initializer, error) {
    base, err := newBaseAppInitializer(AppNameMyapp)
    if err != nil {
        return nil, err
    }
    return &myappInitializer{
        baseAppInitializer: base,
    }, nil
}

func (m *myappInitializer) Initialize() error {
    return m.Init()
}

func (m *myappInitializer) Close() error {
    return m.baseAppInitializer.Close()
}
```

### 2. 注册应用

在 `init.go` 的 `initializerCreators` 中添加：

```go
var initializerCreators = map[string]InitializerFunc{
    AppNameDemo:  newDemoappInitializer,
    AppNameMyapp: newMyappInitializer,
}
```

### 3. 添加常量

在 `constant.go` 中添加：

```go
const (
    AppNameDemo  = "demo"
    AppNameMyapp = "myapp"
)
```

## 配置文件

配置文件路径：`backend/apps/{appName}/config/config.yaml`

```yaml
log:
  default:
    service: myapp
    level: info
    writer: file
    dir: ../../../log
  gorm:
    level: warn

db_configs:
  - dsn: "postgres://postgres:password@127.0.0.1:5432/mydb?sslmode=disable&TimeZone=Asia/Shanghai"

redis_config:
  service: myapp
  addr: 127.0.0.1:6379
```
