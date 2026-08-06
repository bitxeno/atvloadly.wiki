
### 1. How many apps can be installed with a free account?

> Each free Apple ID can register up to 10 apps and activate up to 3 apps simultaneously. Installing more than 3 will cause previously installed apps to become unavailable.

### 2. Unable to find AppleTV


> 1. Please turn off the VPN, restart the AppleTV, re-enter pairing mode, make sure **[Tool]** can detect devices of the `_remotepairing-manual-pairing._tcp` type, and pair again.
> 
> 2. Try restart `avahi-deamon` service
>
> 3. Try using `privileged: true` in your docker-compose.yml or `--privileged` in your docker run command instead of `--security-opt seccomp:unconfined`.

### 3. Failed to log in to Apple account

> This may have triggered Apple's risk control. Apple has login restrictions for certain regions. You can try adding a proxy in the settings. Alternatively, try creating a new account.

### 4. IPA crashes after installation

> If the IPA requires permissions such as CloudKit, only paid developer accounts can sign and enable them. After sideloading with atvloadly, the IPA's `Bundle Identifier` will be modified, and some IPAs may restrict this, causing crashes.

### 5. Installation failure after system upgrade.

> After upgrading the system, re-pairing is required. Generally, newly released systems are not supported. It is recommended to disable automatic system updates.

### 6. Can App-specific passwords be used for passwords? Is it more secure this way?

> Currently does not support it.


## 

### 1、免费帐号可以安装多少个应用

> 每个免费帐号最多注册 10 个 App，而且只能同时激活 3 个 App，安装超过 3 个后，会导致前面已安装的 App 变为不可用

### 2、找不到 AppleTV

> 1. 请关闭 VPN，并重启 AppleTV，重新进入配对模式，确保在[**工具**]菜单中能发现 `_remotepairing-manual-pairing._tcp` 类型的设备，并重新配对连接
>
> 2. 尝试重启 `avahi-deamon` 服务
>
> 3. 可以尝试在 docker-compose.yml 中使用 `privileged: true` 或在 docker run 命令中使用 `--privileged` 替代 `--security-opt seccomp:unconfined`。

### 3、登陆苹果帐号失败

> 可能触发了苹果的风控，苹果对部分地区登录有限制，可以尝试在设置中添加代理试下。或者新建个帐号再试下。

### 4、IPA 安装后闪退

> 假如 IPA 需要 CloudKit 等权限，只有付费开发者帐号才能签名开通。atvloadly 侧载后会修改 IPA 的 `Bundle Identifier`，部分 IPA 也会限制导致闪退。

### 5、升级系统后安装失败

> 升级系统后需要重新配对，一般新出的系统都不支持，建议关闭系统自动更新

### 6、密码可以使用 App-specific password 吗，这样安全些

> 目前不支持
