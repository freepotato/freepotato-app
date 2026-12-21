# free potato · iOS 客户端

**自由土豆（free potato）** 的 iOS 客户端，SwiftUI 编写，iOS 17+。

只用站点的一个接口：启动时先读本地缓存立刻出内容，再比对 `generated` 拉取增量，离线也能读。

- 站点：<https://freepotato.github.io/>
- 站点源码：<https://github.com/freepotato/freepotato.github.io/>

## 构建

需要 Xcode 15+ 与 [XcodeGen](https://github.com/yonaskolb/XcodeGen)。

```bash
xcodegen generate          # 改过 project.yml 后重新生成工程
open FreePotato.xcodeproj
```

工程由 `project.yml` 描述，Bundle ID 为 `io.freepotato.reader`。

## 目录结构

```
FreePotato/           应用源码：Views、Models、FeedStore、Theme、PostDocument
FreePotatoUITests/    冒烟 UI 测试
project.yml           XcodeGen 工程描述
```

## 数据

`FeedStore` 只请求 <https://freepotato.github.io/posts.json>，把全量数据缓存到 Application Support，供离线阅读。接口说明见站点仓库的 README。
