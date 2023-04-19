# VSCode 设置文件同步提交到 github

1. VSCode 开启并登录 Settings Sync , 同步到 github 需要授权，完成授权。
2. VSCode 边栏显示 Source Control 按钮。
3. github 创建个人访问令牌。<https://github.com/settings/tokens>
4. github 设置 Keep my email addresses private 为 true 并记录 github.com 的 noreply 伪 email address ，且 Block command line pushes that expose my email  设为 false 。<https://github.com/settings/emails>
5. VSCode 项目目录下，配置 git 参数。  <https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-personal-account-on-github/managing-email-preferences/setting-your-commit-email-address#setting-your-commit-email-address-in-git>

```bash
$git config  user.email "noreply_email"
$git config  user.name "user_name"
$git remote set-url origin https://user_name:个人访问令牌@github.com/sampleuser/sampleproject.git
//检查设置：$git remote -v
```
---