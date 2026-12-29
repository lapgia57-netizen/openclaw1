# OpenClaw 🦞 — Trợ lý của bạn, trên thiết bị của bạn, trong các cuộc trò chuyện của bạn

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/openclaw/openclaw/main/docs/assets/openclaw-banner-light.png">
    <img src="https://raw.githubusercontent.com/openclaw/openclaw/main/docs/assets/openclaw-banner-dark.png" alt="OpenClaw — EXFOLIATE! EXFOLIATE! Trợ lý AI của bạn, chạy ngay trên thiết bị của chính bạn.">
  </picture>
</p>

<p align="center">
  <a href="https://github.com/openclaw/openclaw/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/openclaw/openclaw/ci.yml?branch=main&style=flat-square&label=ci" alt="Trạng thái CI"></a>
  <a href="https://www.npmjs.com/package/openclaw"><img src="https://img.shields.io/npm/v/openclaw?style=flat-square&label=npm" alt="Phiên bản npm"></a>
  <a href="https://nodejs.org"><img src="https://img.shields.io/node/v/openclaw?style=flat-square" alt="Phiên bản Node.js"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green?style=flat-square" alt="Giấy phép: MIT"></a>
  <a href="https://openclaw.ai/discord?from=github-openclaw-readme-badge"><img src="https://img.shields.io/discord/1456350064065904867?label=discord&logo=discord&logoColor=white&color=5865F2&style=flat-square" alt="Discord"></a>
</p>

OpenClaw là một trợ lý AI mã nguồn mở chạy ngay trên máy tính của bạn và kết nối với bạn qua các kênh bạn đã dùng: Discord, iMessage, Slack, Teams, Telegram, WhatsApp cùng hơn 20 kênh khác, kèm ứng dụng gốc cho macOS, iOS, Android, Windows và Linux. Một Gateway có thể vận hành nó như một claw cá nhân trên laptop hoặc một [claw nhiều người dùng (multiplayer claw)](https://docs.openclaw.ai/start/multiplayer) dùng chung — khác biệt duy nhất nằm ở cấu hình.

**Hoàn toàn của bạn, không ràng buộc.** Trạng thái, bộ nhớ và thông tin xác thực nằm trên phần cứng của bạn. Các mô hình và agent harness (Claude, Codex, mô hình local) là các plugin có thể hoán đổi mà không cần thay đổi phần còn lại. Prompt của bạn chỉ gửi tới nhà cung cấp mô hình và nền tảng chat mà bạn cấu hình, cùng bất kỳ bản xuất chẩn đoán nào do chính bạn bật. OpenClaw được bảo trợ bởi [OpenClaw Foundation](https://openclaw.org), một tổ chức 501(c)(3) độc lập, không có gói trả phí, dịch vụ lưu trữ hay token. Luận điểm kiến trúc — gateway đáng tin cậy, thực thi không mặc định tin cậy, chính sách ép buộc bằng mã — nằm tại [Why OpenClaw](https://docs.openclaw.ai/start/why-openclaw).

**Kiểm tra cập nhật và telemetry.** Tính năng kiểm tra cập nhật hằng ngày được bật mặc định. Dịch vụ cập nhật của Foundation ghi nhận phiên bản, thông tin nền tảng và suy ra vị trí gần đúng từ yêu cầu. Số liệu thống kê tính năng ẩn danh là tùy chọn (opt-in). Số lượt cài đặt không định danh và kết quả cập nhật có thể được báo cáo mà không cần bật thống kê tính năng, nhưng chỉ khi bên nhận công bố hỗ trợ. Đặt `update.checkOnStart: false` để dừng telemetry cập nhật của Gateway và tự động cập nhật. Xem [những gì được gửi và cách tắt](https://docs.openclaw.ai/gateway/telemetry).

[Website](https://openclaw.ai) · [Tài liệu](https://docs.openclaw.ai) · [Bắt đầu](https://docs.openclaw.ai/start/getting-started) · [Why OpenClaw](https://docs.openclaw.ai/start/why-openclaw) · [FAQ](https://docs.openclaw.ai/help/faq) · [Tầm nhìn](VISION.md) · [DeepWiki](https://deepwiki.com/openclaw/openclaw)

## Cài đặt

Trình cài đặt hỗ trợ macOS, Linux và Windows, đồng thời tự cấp phát runtime Node.js tương thích khi cần.

```bash
# macOS / Linux / WSL2
curl -fsSL [https://openclaw.ai/install.sh](https://openclaw.ai/install.sh) | bash

# Windows PowerShell
iwr -useb [https://openclaw.ai/install.ps1](https://openclaw.ai/install.ps1) | iex

Bạn đã tự quản lý Node.js? Hãy cài gói đã xuất bản thay thế (Node 24.16.0+ trên nhánh 24.x hoặc 26.1.0+; khuyến nghị mạnh 24.24.0+ / 26.15.1+ vì lý do bảo mật):
npm install -g openclaw@latest --allow-scripts=openclaw

Lệnh trên dành cho npm 12 hoặc npm 11.16+. Trên npm 11.15 trở xuống, hãy bỏ --allow-scripts=openclaw. Xem hướng dẫn cài đặt để biết hợp đồng lifecycle script, Docker, Nix và các cách triển khai khác.
Bắt đầu nhanh
Với bản cài mới, các script cài đặt sẽ tự khởi chạy quá trình onboarding. Hãy hoàn tất trình hướng dẫn mở ra. Nếu bạn cài gói trực tiếp bằng npm, pnpm hoặc Bun, hãy chạy:
openclaw onboard --install-daemon

Sau khi onboarding:
openclaw gateway status
openclaw dashboard

Onboarding sẽ kiểm tra quyền truy cập mô hình, tạo workspace và cấu hình Gateway. Lệnh cuối mở Control UI; hãy gửi một tin nhắn tại đó để xác nhận trợ lý hoạt động. Xem hướng dẫn bắt đầu để thiết lập kênh và xử lý sự cố.
Cách các thành phần liên kết
 * Gateway là mặt phẳng điều khiển cục bộ cho phiên (session), công cụ, sự kiện và kết nối kênh.
 * Control UI, CLI và TUI kết nối tới Gateway.
 * Channels đưa trợ lý tới WhatsApp, Telegram, Slack, Discord, Google Chat, Signal, iMessage và các dịch vụ nhắn tin khác.
 * Companion apps và nodes bổ sung giọng nói, Canvas, camera, màn hình và thao tác cục bộ trên thiết bị ở các nền tảng được hỗ trợ.
OpenClaw hoạt động với cả nhà cung cấp mô hình lưu trữ đám mây lẫn chạy cục bộ. Hệ thống công cụ (tools), kỹ năng (skills) và plugin mở rộng năng lực của trợ lý.
Bảo mật
Hãy coi mọi tin nhắn đến là dữ liệu đầu vào không đáng tin cậy. Các kênh hỗ trợ DM ghép cặp người gửi lạ theo mặc định; phê duyệt yêu cầu ghép cặp bằng openclaw pairing approve <channel> <code>.
Công cụ chạy trực tiếp trên máy chủ (host) cho phiên chính trừ khi bạn cấu hình sandbox. Hãy đọc hướng dẫn bảo mật, sổ tay phơi nhiễm (exposure runbook) và hướng dẫn sandbox trước khi kết nối người dùng khác hoặc mở Gateway ra bên ngoài.
Tài liệu
| Mục tiêu | Bắt đầu tại đây |
|---|---|
| Cấu hình mô hình và xác thực | Models · Model providers |
| Kết nối dịch vụ nhắn tin | Channels |
| Thêm công cụ, kỹ năng và plugin | Tools · Skills · Plugins · ClawHub |
| Chạy ứng dụng và device node | Platforms · Nodes |
| Dùng CLI và lệnh trong chat | CLI reference · Slash commands |
| Cấu hình hoặc vận hành Gateway | Configuration · Architecture · Updating · Release channels |
Phát triển
Kho mã nguồn là một pnpm workspace. Không hỗ trợ chạy npm install thuần ở thư mục gốc.
git clone --single-branch --filter=blob:none [https://github.com/openclaw/openclaw.git](https://github.com/openclaw/openclaw.git)
cd openclaw
pnpm install
pnpm build
pnpm ui:build

Xem CONTRIBUTING.md cho quy trình đóng góp và hướng dẫn thiết lập từ mã nguồn cho vòng lặp phát triển.
Quản trị
OpenClaw được phát triển công khai bởi OpenClaw Foundation, một tổ chức 501(c)(3) độc lập. Foundation tuyển dụng đội ngũ nòng cốt và ký phát hành. Các nhà tài trợ và nhà tài trợ hạ tầng hỗ trợ Foundation; không ai trong số họ sở hữu hay chỉ đạo dự án. OpenAI là nhà tài trợ, không phải chủ sở hữu.
Cộng đồng
Xem CONTRIBUTING.md cho thông tin duy trì viên và hướng dẫn đóng góp; các PR có hỗ trợ AI được chào đón.
Dùng bộ chọn issue để báo lỗi và đề xuất tính năng, nhận hỗ trợ chính thức tại community.openclaw.ai, và báo cáo lỗ hổng qua SECURITY.md. Các tính năng mới thường nằm trong plugin xây dựng trên plugin SDK và chia sẻ qua ClawHub.
OpenClaw được xây dựng cho Molty — một trợ lý AI tôm hùm không gian — bởi Peter Steinberger và cộng đồng. Khám phá câu chuyện dự án, soul.md, trang của Peter, Star History và @openclaw.
Trân trọng cảm ơn Mario Zechner vì sự hỗ trợ và dự án pi, cùng Adam Doppelt vì tên miền lobster.bot.
Nhà tài trợ và đơn vị bảo trợ
Foundation được tài trợ bởi các đơn vị gồm Amazon, Lobster Computer Company, Offline Holdings, OpenAI, Red Hat và Đại học Michigan, cùng hỗ trợ hạ tầng từ Blacksmith, Convex, GitHub, NVIDIA và Vercel.
<table>
<tr>
<td align="center"><a href="https://blacksmith.sh/"><picture><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/openclaw/openclaw/main/docs/assets/sponsors/blacksmith-light.svg"><img src="https://raw.githubusercontent.com/openclaw/openclaw/main/docs/assets/sponsors/blacksmith.svg" alt="Blacksmith" height="28"></picture></a></td>
<td align="center"><a href="https://www.convex.dev/"><picture><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/openclaw/openclaw/main/docs/assets/sponsors/convex-light.svg"><img src="https://raw.githubusercontent.com/openclaw/openclaw/main/docs/assets/sponsors/convex.svg" alt="Convex" height="24"></picture></a></td>
<td align="center"><a href="https://github.com/"><picture><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/openclaw/openclaw/main/docs/assets/sponsors/github-light.svg"><img src="https://raw.githubusercontent.com/openclaw/openclaw/main/docs/assets/sponsors/github.svg" alt="GitHub" height="28"></picture></a></td>
<td align="center"><a href="https://www.nvidia.com/"><picture><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/openclaw/openclaw/main/docs/assets/sponsors/nvidia.svg"><img src="https://raw.githubusercontent.com/openclaw/openclaw/main/docs/assets/sponsors/nvidia-dark.svg" alt="NVIDIA" height="28"></picture></a></td>
<td align="center"><a href="https://github.com/openai"><picture><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/openclaw/openclaw/main/docs/assets/sponsors/openai-light.svg"><img src="https://raw.githubusercontent.com/openclaw/openclaw/main/docs/assets/sponsors/openai.svg" alt="OpenAI" height="28"></picture></a></td>
<td align="center"><a href="https://www.redhat.com/"><picture><source media="(prefers-color-scheme: light)" srcset="docs/assets/sponsors/redhat-light.svg"><img src="docs/assets/sponsors/redhat.svg" alt="Red Hat" height="28"></picture></a></td>
<td align="center"><a href="https://vercel.com/"><picture><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/openclaw/openclaw/main/docs/assets/sponsors/vercel-light.svg"><img src="https://raw.githubusercontent.com/openclaw/openclaw/main/docs/assets/sponsors/vercel.svg" alt="Vercel" height="24"></picture></a></td>
</tr>
</table>
Người đóng góp
Cảm ơn tất cả các clawtributor:
<!-- Giữ nguyên khối clawtributors:start ... clawtributors:end từ file gốc -->
Giấy phép
MIT © OpenClaw Foundation. Xem THIRD_PARTY_NOTICES.md đối với mã nguồn được tích hợp hoặc chuyển thể.

