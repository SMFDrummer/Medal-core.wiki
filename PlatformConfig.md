# `package` config.PlatformConfig

渠道配置接口

```kotlin
interface PlatformConfig {
    val salt: String
    var channel: Channel
    val host: GameHost
}
```

> `salt`：IOS/Android 盐值

> `channel`：渠道 [Channel](Channel)

> `host`：所属 [GameHost](Host)

# 使用

```kotlin
data object AndroidConfig : PlatformConfig
data object IOSConfig : PlatformConfig
```

# 调用

```kotlin
config.`<value>`
```

详见：[PlatformManager](PlatformManager)