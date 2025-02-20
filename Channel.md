# `package` api.Channel

渠道枚举

```kotlin
enum class Channel(
    val appId: Int,
    val channelId: Int,
    val packageName: String,
    val channelName: String,
) {
    val version: String
}
```

> `appId`： APP序号，固定值 `109`，`IOS` 为 `-1` 无指向，因为 `IOS` 不包含这个值

> `channelId`：渠道序号

> `packageName`：APP包名

> `channelName`：渠道名，用于在 [`GetLatestVersion`](GetLatestVersion) 中联系渠道与对应版本

> `version`：版本号

## 使用

```kotlin
platformManager.switchToAndroid(channel: Channel)
```

详见：[PlatformManager](PlatformManager)

## 调用

```kotlin
config.channel
```

详见：[PlatformConfig](PlatformConfig)