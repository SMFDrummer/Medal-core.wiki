# 开始使用

首先，项目需要一些前提条件才能运行。

## 声明最新版本

[GetLatestVersion.kt](https://github.com/SMFDrummer/Medal-core/blob/main/shared/src/commonMain/kotlin/service/GetLatestVersion.kt)

```kotlin
latestVersion = getLatestVersion()
```

> API 属性
>
> lateinit var latestVersion: Map<String, LatestVersions.LatestVersion>
>
> suspend fun getLatestVersion(): Map<String, LatestVersions.LatestVersion>

在这里，`latestVersion` 为全局变量，用于存储最新版本号

`getLatestVersion` 函数会从服务器获取最新版本号

**若发生 suspend API 失效或其他网络因素影响，请自行赋值**

## 初始化渠道

[PlatformMamager.kt](https://github.com/SMFDrummer/Medal-core/blob/main/shared/src/commonMain/kotlin/manager/PlatformManager.kt)

```kotlin
platformManager.switchToAndroid(Channel.Official) // 初始化至安卓官服
platformManager.switchToIOS() // 初始化至苹果官服
```

> API 属性
>
> fun switchToAndroid(channel: Channel)
>
> fun switchToIOS()

`platformManager` 为全局变量，全局唯一平台管理器实例

若想切换至其他更多渠道，请在[Channel.kt](https://github.com/SMFDrummer/Medal-core/blob/main/shared/src/commonMain/kotlin/api/Channel.kt)
枚举中调用其他渠道

**目前，Medal-core 仅支持安卓官服及苹果官服通过账号密码获取 token，其他渠道烦请声明用户时注明 token，否则程序会报错**

## 声明数据包

[Packet.kt](https://github.com/SMFDrummer/Medal-core/blob/main/shared/src/commonMain/kotlin/packet/Packet.kt)

Medal-core 并非直接调用 API，而是通过反射数据包结构进行调用发包，所以需要声明数据包

下面是一个数据包声明示例，你可以根据自己的需求进行定义数据包结构

`V316.kt`
```kotlin
package com.example.packets

/**
 * Android 获取账号信息
 */
@PacketIdentifier("V316")
class V316(override val user: User) : Packet() {
    override val identifier: String = "V316"

    @Serializable
    data class Data(
        @SerialName("b") val b: String = "0",
        @SerialName("n") val n: String = "",
        @SerialName("pi") val pi: String,
        @SerialName("sk") val sk: String,
        @SerialName("ui") val ui: String,
    )

    override fun build(): Pair<String, JsonObject> =
        identifier to Json.by(JsonFeature.EncodeDefaults).encodeToJsonElement(
            Data(
                pi = user.credential.personalId,
                sk = user.credential.securityKey,
                ui = user.credential.userId,
            )
        ).jsonObject
}
```

然后，你需要全局声明你构建的数据包结构所在的软件包

```kotlin
packetsPackage = "com.example.packets"
```

> API 属性
>
> lateinit var packetsPackage: String

以上声明的数据包结构将会被反射调用，所以请确保你的数据包结构符合 Medal-core 的数据包结构

详情请见[构建数据包结构](#构建数据包结构)

# 结语

现在就大功告成了，你可以正常使用 Medal-core 做你想做的事情了
