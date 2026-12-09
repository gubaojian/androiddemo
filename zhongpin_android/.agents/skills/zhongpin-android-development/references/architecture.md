# 众品 Android 架构地图

## 工程概况

- 根工程名：`PinHuaXia`
- Gradle：8.14.2；Android Gradle Plugin：8.9.1；Kotlin：2.1.0
- `app`：Android application，`compileSdk 36`、`minSdk 23`、`targetSdk 34`
- `common`：Android library，主要用于 RecyclerView ItemDecoration 等辅助代码；业务主体不在该模块
- 业务源码约 519 个 Kotlin/Java 文件、约 5.7 万行；约 114 个 Activity、14 个 Fragment、164 个 ViewModel、161 个 Repository、43 个 Adapter

`app` 使用 Java 8 字节码，`common` 使用 Java 11 字节码。`app` 同时启用了 Compose 和 ViewBinding，但现有业务界面主要使用 XML/ViewBinding。

## 主要目录

```text
app/src/main/java/com/zhongpin/mvvm_android/
|-- MyApplication.kt          Application、全局 ViewModelStore、第三方初始化
|-- app/                      应用生命周期监听
|-- base/                     Activity/Fragment/ViewModel/Repository 基类
|-- bean/                     API DTO、请求条件、跨页面事件
|-- biz/utils/                企业用户信息、权限、加密等业务工具
|-- common/                   环境、登录、通用工具、LoadSir 占位页
|-- location/                 高德单次定位
|-- network/                  ApiService、Retrofit、响应扩展、异常归一化
|-- service/                  前台通知与 WebSocket
|-- ui/                       按业务域组织的页面
|-- view/                     自定义 View、Popup、BottomSheet、Dialog
`-- lib_base/                 兼容旧工程的通用底座代码
```

## 核心业务域

- 首页：`ui/home`
- 登录、注册、找回密码、实名认证：`ui/login`、`ui/register`、`ui/find`、`ui/setpwd`、`ui/verify`
- 企业与成员：`ui/mine/company`
- 订单、采购单、收货、质量反馈：`ui/order`、`ui/shouhuo`、`ui/feedback`
- 支付与账户：`ui/pay`
- 发采购需求：`ui/buy`
- 个人中心：`ui/me`
- 统一导航、权限、选择器、更新、图片和对话框入口：`ui/common/GoPages.kt`

## 启动与全局状态

`MyApplication` 在 `attachBaseContext` 和 `onCreate` 中初始化环境，注册 Activity 生命周期，配置 LoadSir、MMKV、微信、支付宝环境、高德定位和后台模块初始化。它本身也是应用级 `ViewModelStoreOwner`，`SharedViewModel` 使用应用级 Provider。

全局用户主要在：

- `common/login/LoginUtils.kt`
- `biz/utils/UserInfoUtil.kt`
- `biz/utils/BizPermissionUtil.kt`
- `base/vm/SharedViewModel.kt`

`AppEnv.env` 决定 API 地址；token、登录手机号和首页缓存 key 带环境后缀。当前默认值指向开发环境，线上和测试地址在 `EnvConstant`。

## 数据链路

```text
XML/ViewBinding UI
  -> Activity/Fragment extends BaseVM*
  -> ViewModel extends BaseViewModel<Repository>
  -> Repository extends BaseRepository
  -> ApiService
  -> BaseResponse<T>
  -> loadState / 页面 LiveData
  -> UI 数据观察与 LoadSir 状态
```

`BaseViewModel` 通过泛型 BaseRepository 反射创建 Repository。Repository 构造器必须是 `MutableLiveData<State>`，否则页面初始化时会失败。

`network/Ext.kt` 是网络与状态桥接层：

- `dataConvert`
- `showLoadingState`
- `requireLogin`
- `mergeError`
- `initiateRequest`
- `initiate2Request` / `initiate3Request` / `initiate4Request` / `initiateNRequest`

`NetExceptionHandle` 把 HTTP、连接超时、主机解析、解析错误和 IO 错误统一转成 `StateType.NETWORK_ERROR`。协程取消会被忽略。

## UI 与状态

- Activity/Fragment 基类提供 ViewModel 和 EventBus 生命周期。
- ViewBinding 通常会生成在 `com.zhilianshidai.pindan.app.databinding`。
- `LoadSir` 有全局 Loading/Error/Empty 回调，也支持 `registerPlaceHolderLoad` 自定义占位视图。
- 常用 key 是 `Constant.COMMON_KEY`；也有一部分页面直接使用 `ApiService` 中的路径常量作为 key。
- 列表适配器以 BRVAH 4 的 `BaseQuickAdapter` 为主，分页页面常配合 SmartRefreshLayout。

## 页面间通信

EventBus 是主要跨页面刷新机制。订阅类必须添加 `@EventBusRegister`，否则基类不会注册。事件载荷集中在 `bean` 中，常见刷新事件包括订单、地址、企业、用户、支付、反馈、发布采购和 tab 切换。

小型参数用 Intent extra。复杂对象或较大表单常用 `ShareParamDataUtils` 暂存在内存，例如订单、支付、会员和价格详情对象。这个对象没有类型安全或生命周期保证，必须按现有流程使用并清理。

## 已知工程风险

- `help.md`、`keystore/` 和若干源码配置中存在凭据或第三方密钥。不要查找后复述，也不要扩散到生成文件、日志或回复中。
- 应用允许明文流量和旧版外部存储，部分权限与存储策略偏旧。不要顺手做无关的平台迁移。
- `BizPermissionUtil.enablePermission` 当前为 `false`，所以方法虽然调用统一拦截器，目前实际业务权限检查会放行；开启它会整体改变现有权限行为。
- Compose 依赖存在但业务页面未普遍采用。混用两套 UI 体系会增加维护成本。
- 单测和仪器化测试仍是模板级别，验证主要依赖编译、调试运行和业务路径回归。
- 工作目录当前没有 Git 元数据。不要使用假设仓库存在的 Git 操作来判断或回滚改动。
