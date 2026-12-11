# 一本日记 Web

PC 浏览器日记应用。React + Vite，IndexedDB 离线优先，连接现有 1Diary API、Supabase Auth 和 OSS 附件服务。

## 本地运行

复制 `.env.example` 为 `.env.local`，填写 Supabase 公共配置后执行：

```bash
pnpm install
pnpm dev
```

登录页支持邮箱密码登录和注册。注册依赖 Supabase Email Provider；开启邮箱确认时，新账号需要先通过验证邮件完成确认。

## CI 与部署说明

GitHub Actions 工作流位于 `.github/workflows/ci-cd.yml`：

- Pull Request 和所有推送到 `main` 的提交自动执行依赖安装、TypeScript 检查、单元测试和生产构建（`Typecheck, test and build`）。
- 生产环境已从阿里云 ECS AppManager 迁移至 Mac mini（`/Users/jacky/Deployments/1diary/web`，由 LaunchAgent `com.jacky.1diary-web` 通过 Caddy 托管在 `:3080`，外部通过 `http://121.43.32.242:3080` 轻量反代），因此已移除旧的 ECS AppManager 自动部署任务，避免误推送回 121 中转机。
