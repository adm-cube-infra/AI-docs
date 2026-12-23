# Cube AI 文档站部署

此仓库运行 Next.js 文档站。模型服务使用 [AI 部署指南](https://github.com/adm-cube-infra/AI/blob/main/Deploy.md)。文档站可独立启动，无需 Portal 或模型数据库。

## 安装与预览

准备 Git、Bun 和 .nvmrc 指定的 Node.js，以下命令使用已加载 nvm 的非特权部署账号。

```bash
git clone https://github.com/adm-cube-infra/AI-docs.git
cd AI-docs
nvm install
nvm use
cp env.example .env.local
chmod 600 .env.local
editor .env.local
bun install --frozen-lockfile
bun run build
bun run start --hostname 127.0.0.1 --port 3100
```

检查 `SOURCE_REPO` 对应的源仓库。仅在启用相应功能时配置 OpenAI 和 Inkeep 凭据，禁止将私钥写入公开的客户端环境变量。首次在另一终端执行 `curl -IL http://127.0.0.1:3100/`，打开中文安装指南和模型 API 页面，检查搜索及静态资源。

## 常驻运行

结束前台进程，使用部署用户在仓库根目录执行。用户级 systemd 在退出登录后需要管理员启用该账号的 linger。

```bash
mkdir -p ~/.config/systemd/user
cat >~/.config/systemd/user/cube-ai-docs.service <<EOF
[Unit]
Description=Cube AI docs
[Service]
WorkingDirectory=$PWD
Environment="PATH=$PATH"
ExecStart=$(command -v bun) run start --hostname 127.0.0.1 --port 3100
Restart=on-failure
[Install]
WantedBy=default.target
EOF
systemctl --user daemon-reload
systemctl --user enable --now cube-ai-docs
```

在独立文档域名的 HTTPS 虚拟主机使用 `location / { proxy_pass http://127.0.0.1:3100; proxy_set_header Host $host; proxy_set_header X-Forwarded-Proto https; }`，保留 `/_next/` 路径。升级时在新目录按锁文件构建，通过验证后切换 WorkingDirectory 并重启。查看 `journalctl --user -u cube-ai-docs` 排查问题。
