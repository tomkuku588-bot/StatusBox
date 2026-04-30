# 状态盲盒协议合规自查记录

检查日期：2026年4月30日

## 检查结论

当前协议文本已按纯本地 HarmonyOS 应用上架口径整理，可作为应用内开屏协议和应用市场隐私声明文本基础。

## 已覆盖项目

- 应用名称、包名、适用系统版本。
- 首次启动展示用户协议与隐私政策，未同意前不进入主功能。
- 明确当前版本无网络请求、无账号登录、无云同步、无广告、无第三方统计或追踪 SDK。
- 明确当前版本不申请通讯录、定位、相机、麦克风、相册、蓝牙、日历等敏感权限。
- 明确完整本地数据范围：状态记录、行为统计、成就、扭蛋、人格、卡片看板、显示设置、协议与引导状态、桌面卡片标识。
- 明确数据处理目的、处理方式和本地 Preferences 存储方式。
- 明确不共享、不转让、不公开披露本地数据。
- 明确数据删除方式：系统设置清除应用数据或卸载应用。
- 明确未成年人使用提示。
- 明确政策变更后会在启动时再次展示协议。
- 保留应用商店详情页联系方式入口。

## 上架前仍需确认

- AppGallery Connect 上架资料中需要填写可访问的隐私声明 URL；建议将 `statusbox-privacy-policy.md` 发布到稳定 HTTPS 页面。
- 应用商店详情页中的联系方式应真实可用，并与隐私声明中的联系方式口径一致：tomkuku588@gmail.com。
- 若后续新增网络请求、账号系统、云同步、支付、广告、第三方 SDK 或敏感权限，需要同步更新协议内容并升级 `StorageService.AGREEMENT_VERSION`。
- 正式包需关闭开发阶段调试数据默认填充，避免审核误判。

## 官方参考

- 华为开发者联盟应用市场接入页：分发信息设置阶段需要填写隐私声明链接。
  https://developer.huawei.com/consumer/cn/appgallery
- 华为开发者政策中心：应用政策包含 Review Guidelines、Age Rating、App Naming、App Copyrights、App Rejection 等审核相关入口。
  https://developer.huawei.com/consumer/en/policy-center/
- 华为隐私保护说明：应用详情页会展示应用提供的隐私政策和检测到的权限；权限访问个人信息前应获得用户同意。
  https://consumer.huawei.com/en/privacy/protect/
