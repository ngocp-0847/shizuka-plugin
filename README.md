# Shizuka plugin cho Claude Code

Marketplace công khai của plugin **shizuka** — kết nối Claude Code tới workspace dự án
SBI FPaaS (wiki, issue/sprint, Drive/Sheet, Slack, DB, memory dự án) qua MCP.

Repo này KHÔNG chứa token hay bí mật nào: đăng nhập bằng OAuth trên trình duyệt, token
do Claude Code giữ và tự làm mới.

## Cài

```bash
curl -fsSL https://project2038.sun-asterisk.vn/shizuka.sh | bash        # macOS / Linux / Git Bash
```
```powershell
irm https://project2038.sun-asterisk.vn/shizuka.ps1 | iex               # Windows PowerShell
```

Hoặc tay:

```bash
claude plugin marketplace add ngocp-0847/shizuka-plugin
claude plugin install shizuka@shizuka
```

Rồi trong Claude Code: `/mcp` → **shizuka** → *Authenticate* → đăng nhập workspace → *Cho phép*.

## Cập nhật

Installer bật tự cập nhật cho marketplace này; tay thì `claude plugin update shizuka@shizuka`.
Danh sách tool đổi trên server được báo ngay qua `notifications/tools/list_changed`;
hỏi Claude "Shizuka có gì mới?" (tool `whats_new`) để xem changelog.

## Nguồn

Repo này được đồng bộ tự động từ thư mục `plugin/` của repo workspace
(`scripts/plugin-release.sh`) — đừng sửa trực tiếp ở đây.
