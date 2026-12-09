---
name: zhongpin-android-development
description: 在众品 Android（PinHuaXia）工程中实现或修改业务页面、API 数据链路、导航、登录与企业权限、跨页面刷新和构建验证。用于 app 模块的 Kotlin/XML 开发；不用于通用 Android 示例或无关仓库。
---

# 众品 Android 开发

## 工作边界

- 工程根目录是 `PinHuaXia`，包含 `app` 业务应用和 `common` 辅助库。绝大多数业务改动位于 `app`。
- 当前页面的实际实现是 XML + ViewBinding。不要因为工程启用了 Compose 依赖就默认用 Compose 重写或新增页面，除非用户明确要求。
- 应用 namespace/applicationId 是 `com.zhilianshidai.pindan.app`，业务源码包名是 `com.zhongpin.mvvm_android`。生成代码时使用前者访问 `R`、`BuildConfig` 和 `databinding`。
- 改动前先找同业务域中最接近的 Activity、Fragment、ViewModel、Repository、Adapter 和布局，沿用其结构。

## 按需读取

- 先定位模块职责、核心业务目录、初始化、网络、状态页和已知风险时，读取 [架构地图](references/architecture.md)。
- 新增或修改 API、页面、列表、导航、登录/企业权限、事件刷新时，读取 [功能实现配方](references/feature-workflows.md)。

## 必须保持的工程约定

- 页面通常继承 `BaseVMActivity<VM>` 或 `BaseVMFragment<VM>`，用生成的 ViewBinding 创建布局，并在 `initView`、`initDataObserver`、`initData` 中分别处理视图、数据和请求。
- Repository 继承 `BaseRepository`，并且应有一个唯一的 `MutableLiveData<State>` 构造参数。`BaseViewModel.mRepository` 通过反射按该签名创建 Repository；改变构造签名会直接破坏运行时实例化。
- ViewModel 继承 `BaseViewModel<Repository>`，通过 `viewModelScope` 和 `initiateRequest` / `initiate2Request` / `initiateNRequest` 发起请求。网络失败统一进入 `NetExceptionHandle`。
- API 返回值使用 `BaseResponse<T>`。页面型请求通常结合 `showLoadingState(loadState, Constant.COMMON_KEY)`；需要登录态的接口结合 `requireLogin()`，服务端 403 会产生 `TokenExpiredEvent`。
- `loadState` 用于页面 LoadSir 状态，`dialogLoadState` 用于操作型弹窗加载。不要把表单提交的临时失败直接覆盖整页内容，除非现有页面就是这个行为。
- 页面加载状态、ViewModel 回写状态和 UI 使用的 key 要一致。新页面若无特殊多区域状态，使用 `Constant.COMMON_KEY`。
- 跨页面导航和登录、企业认证、业务权限拦截优先放在 `ui/common/GoPages.kt` 或已有工具中，不要在多个点击回调里复制判断。
- 页面跳转前仍要确认目标 Activity 已在 `app/src/main/AndroidManifest.xml` 注册，并匹配现有竖屏、主题和软键盘配置。
- 跨页面刷新主要使用 EventBus。订阅方类上必须有 `@EventBusRegister`，事件方法使用 `@Subscribe(threadMode = ThreadMode.MAIN)`；基类负责注册和注销。
- 大对象或复杂表单不要硬塞进 Intent。工程已有 `ShareParamDataUtils` 作为页面间内存传递约定，但它是进程内全局状态，消费方要清理，不能作为持久化。

## 修改流程

1. 先确认业务域和同类页面，阅读现有实现及对应布局。
2. 找到 API 路径与 DTO 的现有写法，再修改 `ApiService`、Repository、ViewModel 和 Activity/Fragment 的完整数据链。
3. 若新增页面，同时处理布局、ViewBinding、底座生命周期、Manifest、导航入口和返回/刷新行为。
4. 若变更登录态、企业认证、订单或支付，检查 `TokenExpiredEvent`、`LoginEvent`、权限和跨页面刷新事件是否仍能闭环。
5. 不擅自切换 `AppEnv` 指向的环境。开发/测试地址依赖内网；环境也会隔离 token 和首页缓存 key。
6. 不把密钥、账号、keystore 密码、推送/地图/支付 App ID 或真实 token 复制到 Skill、日志、测试快照或回复中。工程内已有若干敏感配置文件与硬编码值，按原位置读取，避免扩散。

## 验证

优先做与改动范围匹配的编译和手工链路验证：

```bash
./gradlew :app:compileDebugKotlin
./gradlew :app:assembleDebug
```

发布构建使用 `./gradlew assembleRelease`，产物位于 `app/build/outputs/apk/release/`。不要未经用户要求直接运行 `build_release.sh`，脚本会删除根目录 APK 后再复制构建产物。

若改动涉及原生库或 16 KB 页大小兼容，可在已有 APK 上运行 `./check_elf_alignment.sh <apk>`。

测试只做编译并不充分时，至少覆盖本次入口、请求成功/失败/空数据、返回刷新、登录过期，以及涉及企业认证与业务权限的分支。现有单元测试主要是模板，不能把“测试通过”当作业务已验证。
