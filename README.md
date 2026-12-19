<div align="center">
  <img src="https://raw.githubusercontent.com/zrmugua/keyfill/main/docs/banner.png" width="100%" alt="KeyFill Banner" />
</div>

**KeyFill** 是一个基于 **libxposed API 102** 的开源 LSPosed 模块（纯 Java / Kotlin 反射实现，无 DexKit、无 `.so` 原生库），主要解决两个痛点：

1. **国产输入法内联自动填充**：为未接入 Android Inline Autofill 的第三方输入法补齐键盘顶栏建议条，让 **1Password**、**Bitwarden / Vaultwarden**、**KeePassDX**、**Proton Pass**、**Google 密码管理工具** 等直接在候选栏点选填充，不再退化为悬浮弹窗。
2. **小米 HyperOS 通行密钥（Passkey）解锁**：解除国行 HyperOS（Android 14–17）由「小米密码」强制接管通行密钥的限制，可在系统设置中自由切换第三方通行密钥服务。

源码与完整说明：https://github.com/zrmugua/keyfill

## 输入法内联自动填充

<div align="center">
  <img src="https://raw.githubusercontent.com/zrmugua/keyfill/main/docs/promo-keyboards.png" width="100%" alt="输入法内联自动填充效果" />
</div>

- 遵循 Android Autofill Inline API，支持置顶图标与多条横向滑动建议，跟随系统与输入法皮肤明暗自动重绘。
- 打字、联想、手写或展开工具面板时自动避让，保留输入法原生入口图标与皮肤底图。

| 输入法 | 包名 |
| :--- | :--- |
| 微信输入法 | `com.tencent.wetype` |
| 超级小爱输入法 | `com.xiaomi.type` |
| 搜狗输入法 / 小米版 | `com.sohu.inputmethod.sogou`<br>`com.sohu.inputmethod.sogou.xiaomi` |
| 百度输入法 / 小米版 | `com.baidu.input`<br>`com.baidu.input_mi` |
| 讯飞输入法 / 小米版 | `com.iflytek.inputmethod`<br>`com.iflytek.inputmethod.miui` |
| 豆包输入法 | `com.bytedance.android.doubaoime` |
| 雨燕输入法 | `com.yuyan.pinyin` |

## HyperOS 通行密钥解锁

<div align="center">
  <img src="https://raw.githubusercontent.com/zrmugua/keyfill/main/docs/promo-passkey.png" width="100%" alt="HyperOS 通行密钥解锁" />
</div>

- **系统设置**：解除凭据服务白名单与强制回滚「小米密码」，可在「密码和账号」中切换 1Password、Bitwarden、Microsoft Authenticator、Google 等。
- **系统框架**：启用「谷歌基础服务」时路由至 GMS 原生凭据选择器与跨设备服务。
- **手机管家**：拦截后台覆写凭据与自动填充服务设置。
- **扫一扫**：放行跨设备 FIDO 通行密钥二维码。

## 安装与配置

**环境要求**：Android 13 – 17（API 33+），支持 libxposed API 102 的 LSPosed。

1. 安装模块，在 LSPosed 管理器中启用 **KeyFill** 并勾选作用域：
   - **必选**：系统框架（`android`）+ 正在使用的已适配输入法；
   - **可选（通行密钥解锁）**：系统设置、手机管家、扫一扫。
   > 也可以只启用模块，再在 KeyFill 首页点击提示项一键申请所需作用域。
2. 重启设备，在系统设置中确认自动填充服务与默认输入法。

> [!IMPORTANT]
> v0.7.0 起包名由 `com.mugua.keyfill` 更换为 `io.github.zrmugua.keyfill`。从旧版迁移需先卸载旧版，安装新版后在 LSPosed 中重新启用并勾选作用域，然后重启，旧版设置不会保留。

> [!TIP]
> 在 HyperOS 等深度定制系统上，建议将密码管理器省电策略设为「无限制」并允许自启动，避免自动填充服务被冻结。

## 开源许可

[Apache License 2.0](https://github.com/zrmugua/keyfill/blob/main/LICENSE)
