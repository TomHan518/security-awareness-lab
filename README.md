🛡️ 企业安全意识培训实验环境

Gophish + Nginx + MailHog（双主机、双网卡）
安全意识培训模拟环境（不捕获密码、企业合规版本）

📌项目简介

本项目提供一个 在企业内部使用的安全意识培训环境。
功能包括：

✔ 模拟钓鱼邮件
✔ 使用 MailHog 捕获邮件（安全、不会外发）
✔ Gophish 管理与统计用户点击行为
✔ Nginx 托管 Awareness 教育页面
✔ 不捕获密码、不记录凭证（安全、合法）

适合作为：

* 安全意识培训课程
* 企业内部教学
* 信息安全实验报告
* 网络安全课程演示


🖧 系统架构

## 系统架构

```text
Internal LAN: 192.168.56.0/24 (Host-Only)

+---------------------------+      +---------------------------+
| Host A                    |      | Host B                    |
| IP: 192.168.56.10         |      | IP: 192.168.56.20         |
| OS: Ubuntu                |      | OS: Ubuntu                |
|                           |      |                           |
| Gophish Admin : 3333      |      | MailHog SMTP : 1025       |
| Gophish Phish : 8080      |      | MailHog Web  : 8025       |
| Nginx (Awareness) : 80    |      | (receives all emails)     |
+---------------------------+      +---------------------------+

---

🚌 网络规划

| 主机名称 | 主要功能          | NAT 网卡 IP     | Host-Only 网卡 IP |
| 主机 A  | Gophish、Nginx    | 自动分配（DHCP） | 192.168.56.10    |
| 主机 B  | MailHog（收件模拟）| 自动分配（DHCP） | 192.168.56.20    |

✔ 两主机可以互相访问
✔ NAT 只用于系统更新，不参与实验邮件传输

---

🖥️ 主机 A（Gophish + Nginx）

IP：192.168.56.10

 1. 安装 Gophish


wget https://github.com/gophish/gophish/releases/download/v0.12.1/gophish-v0.12.1-linux-64bit.zip
unzip gophish*.zip
cd gophish


 2. 修改 Gophish 配置为 8080 + 3333

编辑 `config.json`：

json
"admin_server": {
    "listen_url": "0.0.0.0:3333",
},
"phish_server": {
    "listen_url": "0.0.0.0:8080",
}


 3. 安装 Nginx（用于 Awareness 页面）


sudo apt update
sudo apt install nginx -y


创建 Awareness 页面目录：


sudo mkdir -p /var/www/awareness
sudo nano /var/www/awareness/index.html


放入你的 Awareness 页面 HTML。

 4. 配置 Nginx 使用端口 80

nginx
server {
    listen 80;
    server_name _;

    root /var/www/awareness;
    index index.html;
}


启用配置：


sudo nginx -t
sudo systemctl restart nginx


---

📮 主机 B（MailHog 邮件服务器）

IP：192.168.56.20

MailHog 用于 接收 Gophish 发送的所有邮件，不会发送到外部互联网。

 1. 安装 MailHog


wget https://github.com/mailhog/MailHog/releases/download/v1.0.1/MailHog_linux_amd64
chmod +x MailHog_linux_amd64
sudo mv MailHog_linux_amd64 /usr/local/bin/mailhog


 2. 使用 systemd 管理


sudo tee /etc/systemd/system/mailhog.service <<EOF
[Unit]
Description=MailHog Service
After=network.target

[Service]
ExecStart=/usr/local/bin/mailhog
Restart=always

[Install]
WantedBy=multi-user.target



sudo systemctl daemon-reload
sudo systemctl enable --now mailhog


 3. MailHog 的端口

| 服务    | 端口       | 说明             |
| ----- | -------- | -------------- |
| SMTP  | 1025 | Gophish 发送邮件使用 |
| WebUI | 8025 | 浏览接收到的邮件       |

访问邮箱地址


http://192.168.56.20:8025


---

🔌 端口规划

主机 A（192.168.56.10）

| 服务                   | 端口       | 说明        |
| -------------------- | -------- | --------- |
| Nginx Awareness      | 80   | 安全培训网站    |
| Gophish Admin        | 3333 | 管理后台      |
| Gophish Phish Server | 8080 | 钓鱼邮件链接落地页 |

主机 B（192.168.56.20）

| 服务           | 端口       | 说明               |
| ------------ | -------- | ---------------- |
| MailHog Web  | 8025 | 模拟邮箱收件箱          |
| MailHog SMTP | 1025 | 接收 Gophish 发送的邮件 |

---

✉️ 配置邮件发送（Gophish → MailHog）

Gophish 中创建 Sending Profile：


SMTP Host: 192.168.56.20:1025
From: IT Support <training@company.com>


点击 *Send Test Email* → 会出现在：


http://192.168.56.20:8025


---

📝 模板与 Landing Page

1. 邮件模板（示例）

<!doctype html>
<html>
  <body>

    <h2>Security Alert</h2>

    <p>Dear {{.FirstName}},</p>

    <p>
      Our system detected unusual activity on your account.
      Please reset your password within 24 hours to ensure it is secure.
    </p>

    <p>
      Click the link below to begin the reset process:
    </p>

    <p>
      <a href="{{.URL}}">Reset your password now</a>
    </p>

    <!-- Tracking pixel -->
    <img src="{{.TrackingURL}}" alt="" style="display:none;" />

    <p>
      Regards,<br>
      IT Support Team<br>
      Company
    </p>

    {{.Tracker}}

  </body>
</html>


2. Landing Page

用于意识培训：
<!doctype html>
<html>
  <body>

    <h2>Security Awareness Exercise</h2>

    <p>
      This page confirms that you have interacted with a simulated
      security awareness training email.
    </p>

    <p>
      This was part of an internal awareness activity designed to help
      employees recognize suspicious messages and avoid phishing risks.
    </p>

    <p>
      Please remember to stay cautious when:
    </p>

    <ul>
      <li>Emails ask you to click unusual links</li>
      <li>Messages request urgent password resets</li>
      <li>Links redirect to unfamiliar websites</li>
      <li>The sender address looks slightly different from official domains</li>
    </ul>

    <p>
      If you have any questions, please contact the IT or Security team.
    </p>

    <p>
      Thank you for participating.
    </p>

  </body>
</html>

📝 特殊情况说明（Important Notes）

在搭建本安全意识培训环境（Gophish + Nginx + MailHog）时，请特别留意以下关键点，以确保实验顺利运行并贴近企业实际演练环境。

1. Nginx 可以不用，但建议使用（更贴近真实企业环境）

本实验的 Awareness 页面（落地页）可以通过两种方式提供：

✔ 方式 A：使用 Gophish 的内置 Landing Page（可选最简方案）

无需安装 Nginx

配置简单，适合快速实验

Landing Page 仅支持静态 HTML（功能有限）

✔ 方式 B：使用 Nginx 提供 Awareness 页面（推荐方案）

可以使用更复杂、更专业的 HTML/CSS 页面

可以加入企业品牌页、反馈页面、日志记录等能力

更贴近企业真实 Web 服务架构

扩展性更强（反向代理、HTTPS、自定义路径等）

➤ 生产级安全意识演练通常采用 独立 Web 服务，因此使用 Nginx 的方案更符合实际。

2. Gophish 与 Nginx 同时使用时必须注意端口冲突

默认端口如下：

服务	默认端口	是否可改
Nginx Web 服务	80	可修改
Gophish 钓鱼页面（phish_server）	80	必须修改（避免冲突）
Gophish 管理后台	3333	可改
MailHog Web UI	8025	可改
MailHog SMTP	1025	可改

解决方式：

Nginx 使用端口 80（正式站点 / Awareness）

Gophish 的 phish_server 改为 8080

例如：

"phish_server": {
  "listen_url": "0.0.0.0:8080"
}


否则两者都会试图占用端口 80，导致服务无法启动。

3. 使用 Go 安装 MailHog 时请注意 Go 版本

使用 go install 安装 MailHog 时，若 Go 版本过低（例如 1.15、1.16），将会出现：

go: downloading ... failed

build failed

无法生成 MailHog 执行文件

建议使用 Go ≥ 1.20

检查版本：

go version


如果版本过低，先升级：

sudo snap install go --classic

4. Gophish 的 Email Template 编辑器必须点击「Source」进入 HTML 模式

Gophish 的编辑器有两个模式：

可视化编辑（默认）

HTML 源码模式（需要点击 Source）

⚠ 仅点击 “HTML” 字样并不会切换模式。
必须点击右上角的 “Source” 按钮。

否则：

HTML 代码会被转义（变成纯文字）

链接无法点击

样式无法生效

跟踪像素 <img src="{{.TrackingURL}}"> 无法正确注入

5. Email Templates 中要正确使用 Variable（变量），否则不会收到任何反馈事件

Gophish 的邮件模板必须包含 Variable（模板变量） 才能：

追踪邮件是否被打开

追踪链接点击

传递 recipient ID（例如 ?rid=...）

关键变量：

变量	用途
{{.FirstName}}	个性化称呼
{{.URL}}	Gophish 注入的钓鱼链接
{{.TrackingURL}}	邮件打开追踪像素
{{.Tracker}}	用于兼容性追踪（可选）

例如你的一个模板必须包含：

<a href="{{.URL}}">Reset your password</a>
<img src="{{.TrackingURL}}" style="display:none;" />


如果不含任何变量：

邮件只会发送，但不会记录「打开、点击」

Campaign 页面没有任何结果

实验失败且不易排查


🚀 完整实验流程

1. 主机 A 安装 Gophish 与 Nginx
2. 主机 B 安装 MailHog
3. Gophish 连接 MailHog 的 SMTP
4. 创建邮件模板 + Landing Page
5. 创建用户组（CSV 导入）
6. 创建 Campaign 并发送邮件
7. 邮件会进入 MailHog（不对外发送）
8. 用户点击链接 → 落地到 Awareness 页面或提示页
9. Gophish 后台查看结果（打开邮件 / 点击链接）
10. 完成安全意识培训报告

---

📜 合规声明

本项目仅适用于：

* 企业授权安全意识培训
* 教学实验室
* 个人学习
* 不包含任何真实密码捕获
* 邮件不会发送到互联网

⚠️ 禁止用于任何未授权环境或攻击行为。


