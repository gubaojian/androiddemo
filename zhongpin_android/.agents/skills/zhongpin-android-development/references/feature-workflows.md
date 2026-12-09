# 功能实现配方

## 修改或新增 API

1. 在 `network/ApiService.kt` 添加 endpoint 常量。
2. 用现有 DTO 命名习惯在 `bean/` 增加或复用模型。
3. 在接口中保持 `suspend`，返回 `BaseResponse<T>`。
4. 在目标业务 Repository 中封装调用，不要在 Activity 中直接调用 `ApiService`。

示意：

```kotlin
@POST(FEATURE_DETAIL)
suspend fun getFeatureDetail(
    @Body parameters: HashMap<String, Any>
): BaseResponse<FeatureDetail>
```

需要登录态的接口在 Repository 或 ViewModel 的聚合结果上调用 `requireLogin()`。页面首次加载需要整页占位状态时调用 `showLoadingState(loadState, Constant.COMMON_KEY)`；一次性和操作型请求更适合 `dialogLoadState`。

保持 Repository 的构造签名兼容：

```kotlin
class FeatureRepository(
    private val loadState: MutableLiveData<State>
) : BaseRepository() {
    suspend fun getDetail(id: Long): BaseResponse<FeatureDetail> {
        return apiService.getFeatureDetail(hashMapOf("id" to id))
            .requireLogin()
            .showLoadingState(loadState, Constant.COMMON_KEY)
    }
}
```

ViewModel 的常规写法：

```kotlin
class FeatureViewModel : BaseViewModel<FeatureRepository>() {
    val detail = MutableLiveData<BaseResponse<FeatureDetail>>()

    fun load(id: Long) {
        initiateRequest({
            detail.value = mRepository.getDetail(id)
        }, loadState)
    }
}
```

多个请求共同决定页面成功状态时，参考 `HomeViewModel`、`AddOrderViewModel` 的 `initiate2Request` / `initiateNRequest` + `mergeError`，并在 `done` 中最后回写页面状态。

## 新增 Activity 页面

1. 在对应 `ui/<domain>/` 创建 Activity、ViewModel、Repository、Adapter。
2. 创建 `activity_<name>.xml`，按现有页面结构放置标题栏、内容区和状态占位目标。
3. Activity 继承 `BaseVMActivity<ViewModel>`，用 `Activity...Binding.inflate`。
4. 在 `initView` 设置监听器并注册 LoadSir 状态页。
5. 在 `initDataObserver` 观察业务数据，在 `initData` 发起加载。
6. 在 Manifest 注册 Activity。
7. 在 `GoPages.kt` 增加或复用入口；需要登录、企业认证或业务权限时使用现有工具。

骨架：

```kotlin
class FeatureActivity : BaseVMActivity<FeatureViewModel>() {
    private lateinit var binding: ActivityFeatureBinding

    override fun createContentViewByBinding(
        inflater: LayoutInflater,
        container: ViewGroup?
    ): View {
        binding = ActivityFeatureBinding.inflate(layoutInflater)
        return binding.root
    }

    override fun initView() {
        super.initView()
        registerDefaultLoad(binding.body, Constant.COMMON_KEY)
        binding.ivBack.setOnClickListener { finish() }
    }

    override fun initDataObserver() {
        super.initDataObserver()
        mViewModel.detail.observe(this) { response ->
            if (response.success) {
                showSuccess(Constant.COMMON_KEY)
                render(response.data)
            } else {
                showError(response.msg, Constant.COMMON_KEY)
            }
        }
    }

    override fun initData() {
        super.initData()
        mViewModel.load(intent.getLongExtra("id", 0L))
    }
}
```

如果页面是 Fragment，按同样顺序使用 `BaseVMFragment` 和 `viewLifecycleOwner`；不要同时保留 Fragment 与 Activity 两套业务状态源。

## 列表与分页

- 优先使用 BRVAH 4 的 `BaseQuickAdapter<T, VH>`。
- 布局项常用 `list_<domain>_item.xml` 或 `list_<domain>_<item>.xml`。
- 一级列表常配合 `SmartRefreshLayout`；分页请求通常从 `pageNo = 1` 开始。
- 空数据和失败要映射到 LoadSir 的 `EMPTY` / `ERROR`，加载更多失败不要误清空已有列表。
- 列表项的点击若会修改上层页面状态，检查现有代码使用 EventBus 还是回调，避免同一次操作触发两次刷新。

## 页面跳转与数据传递

- 简单值：`Intent.putExtra`。
- 跨页面通知：在 `bean` 定义事件，发布 `EventBusUtils.postEvent`，接收类添加 `@EventBusRegister` 和 `@Subscribe(threadMode = ThreadMode.MAIN)`。
- 大对象：沿用 `ShareParamDataUtils.putParams/getParams`，页面消费后清理；不要把它变成长期缓存。
- 回到主 tab：现有 `SwitchToMainTabEvent` 与 `SwitchToOrderSubTabEvent` 组合；具体延时和顺序只按已验证流程调整。

## 登录、企业认证和业务权限

- 入口操作先使用 `LoginUtils.ensureLogin`。
- 下单、查看订单、公司管理等操作先走 `GoPages.kt` 中的业务 go 方法，不要只做登录判断。
- 企业认证状态主要来自 `UserInfoUtil.hasCompanyVerified()` 与 `companyInfo`。
- 403/token 过期由响应扩展发布 `TokenExpiredEvent`，`MainActivity` 统一清理 token、回到主页面并拉起登录。新功能不要再实现一套全局退出逻辑。
- 修改 `BizPermissionUtil.enablePermission` 会影响所有权限入口，使用前要评估角色权限数据是否完整。

## 事件刷新闭环

写操作完成后，至少确认以下消费方：

- 当前列表/详情是否重新加载。
- 返回栈上一页是否收到刷新或删除事件。
- 首页汇总数据是否失效。
- 订单、企业、用户或支付相关的全局状态是否同步。

不要仅调用 `finish()` 假设上一页一定会刷新。优先复用已经存在的领域事件，例如订单变更、地址变更、企业信息变更、用户信息变更和支付信息变更。

## 构建与问题定位

```bash
./gradlew :app:compileDebugKotlin
./gradlew :app:assembleDebug
./gradlew :app:assembleRelease
```

常见故障定位：

- 页面打开即崩溃且与 ViewModel 相关：先检查 Repository 是否只有一个 `MutableLiveData<State>` 构造参数。
- ViewBinding 无法解析：确认包前缀是 `com.zhilianshidai.pindan.app.databinding`，并等待 Gradle 生成或重新同步。
- 页面一直停在占位：检查 ViewModel 是否回写 `loadState`，以及 register/show 使用的 key 是否一致。
- 登录后数据不刷新：检查登录、token 过期和领域变更事件是否正确发布。
- 点击后 ActivityNotFound：检查 Manifest 是否注册，并核对完整包名。
