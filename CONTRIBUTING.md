# Đóng góp cho OpenClaw

Chào mừng đến với bể tôm hùm! 🦞

## Liên kết nhanh

- **GitHub:** https://github.com/openclaw/openclaw
- **Tầm nhìn:** [`VISION.md`](VISION.md)
- **Hỗ trợ:** https://community.openclaw.ai/
- **Discord:** https://openclaw.ai/discord?from=github-openclaw-contributing
- **X/Twitter:** [@openclaw](https://x.com/openclaw)

## Đội ngũ duy trì (Maintainers)

Đội ngũ OpenClaw Foundation và các Core Maintainer hiện tại được liệt kê trên
trang thành viên của OpenClaw: https://www.openclaw.org/people

## Cách đóng góp

1. **Lỗi & bản sửa nhỏ** → Mở PR nếu lỗi xảy ra trong sử dụng thực tế hoặc maintainer đã chấp nhận issue. Xem [Sửa những vấn đề người dùng thực sự gặp phải](#fix-problems-people-actually-hit).
2. **Tính năng mới / kiến trúc** → Mở [GitHub Issue](https://github.com/openclaw/openclaw/issues/new/choose) hoặc hỏi trên Discord trước. Hầu hết tính năng sẽ không được nhận vào lõi mà nên phát triển thành plugin bên thứ ba bằng plugin SDK của chúng tôi.
3. **PR chỉ tái cấu trúc mã nguồn (refactor-only)** → Đừng mở PR. Chúng tôi không chấp nhận thay đổi chỉ để refactor trừ khi maintainer yêu cầu rõ ràng như một phần của bản sửa lỗi cụ thể.
4. **PR chỉ sửa test/CI cho các lỗi `main` đã biết** → Đừng mở PR. Đội ngũ Maintainer đã theo dõi các lỗi đó, và những PR chỉ tinh chỉnh test hoặc CI để đuổi theo chúng sẽ bị đóng trừ khi cần thiết để xác thực bản sửa lỗi mới.
5. **Câu hỏi và hỗ trợ cài đặt** → [Hỗ trợ chính thức của OpenClaw](https://community.openclaw.ai/)

## Clone mã nguồn

Để tạo bản checkout phát triển, hãy làm theo [hướng dẫn phát triển trong README](README.md#development).
Bản clone bao gồm toàn bộ lịch sử commit của nhánh mặc định. Git sẽ tải nội dung tệp cũ hơn khi bạn cần.

Nếu bạn sử dụng công cụ PR của maintainer, hãy làm theo [hướng dẫn thiết lập workspace](contributing/reference/scripts/pr-tooling.md#qualify-the-workspace-before-review).

## Định tuyến Issue, PR và liên hệ

Hãy bắt đầu từ bảng định tuyến này trước khi tạo mục trên GitHub:

| Tình huống                                                | Sử dụng                                                                                                          | Bằng chứng bắt buộc                                                                                                     |
| -------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| Lỗi sản phẩm, hồi quy (regression), sập (crash) hoặc lỗi hành vi | [Báo cáo lỗi](https://github.com/openclaw/openclaw/issues/new?template=bug_report.yml)                            | Các bước tái hiện, hành vi kỳ vọng vs thực tế, phiên bản, OS, model/provider route khi liên quan, log/ảnh chụp, tác động |
| Lỗi tài liệu hoặc tài liệu thiếu/mâu thuẫn               | [Báo cáo lỗi tài liệu](https://github.com/openclaw/openclaw/issues/new?template=docs_bug_report.yml)              | Đường dẫn hoặc URL tài liệu bị ảnh hưởng, các bước xác minh, nội dung kỳ vọng, nội dung thực tế, tác động, bằng chứng   |
| Tính năng mới, thay đổi kiến trúc hoặc cải tiến sản phẩm | [Yêu cầu tính năng](https://github.com/openclaw/openclaw/issues/new?template=feature_request.yml) hoặc Discord trước | Vấn đề, giải pháp đề xuất, phương án thay thế, tác động, ví dụ hoặc tiền lệ                                           |
| Onboarding, hỗ trợ cài đặt hoặc câu hỏi hỗ trợ chung     | [Hỗ trợ chính thức của OpenClaw](https://community.openclaw.ai/)                                                  | Không mở GitHub issue trừ khi có lỗi sản phẩm cụ thể hoặc lỗ hổng tài liệu rõ ràng                                      |
| Lỗ hổng bảo mật                                          | Xem [Báo cáo lỗ hổng](#report-a-vulnerability) bên dưới                                                           | Không mở issue công khai cho các báo cáo bảo mật riêng tư                                                               |
| PR cho issue hiện có hoặc mới tạo                        | Dùng [PR template](.github/pull_request_template.md)                                                              | Ghi rõ `Closes #<issue>` hoặc `Related: #<issue>`, vấn đề, nội dung đã thay đổi và tác động tới người dùng              |

Đối với công việc do agent thực hiện hoặc không tầm thường, hãy tạo hoặc dùng lại issue trước rồi mới mở PR tương ứng. Lỗi và bản sửa rất nhỏ có thể gửi PR trực tiếp nếu đáp ứng quy tắc bên dưới, nhưng hãy liên kết ngữ cảnh hiện có và giải thích thay đổi bằng lời của bạn.

### Sửa những vấn đề người dùng thực sự gặp phải

Một PR sửa lỗi cần một trong hai điều kiện sau:

- **Lỗi thực tế:** liên kết một issue mô tả điều đã xảy ra, hoặc tự mô tả phiên bản bị ảnh hưởng, các bước và kết quả quan sát được. Nếu issue đã giải thích lỗi, chỉ cần liên kết một lần và tóm tắt tác động. Nếu không, hãy đính kèm hoặc liên kết log/đầu ra đã che thông tin nhạy cảm từ lần chạy bị lỗi.
- **Issue đã được maintainer chấp nhận:** với các vấn đề bạn không thể chứng minh lỗi khi chạy thực tế (ví dụ phát hiện khi đọc mã nguồn như "chỗ này có thể cắt mất emoji", "đầu vào này chưa được kiểm tra"), hãy mở issue và chờ maintainer chấp nhận trước khi mở PR.

Cách bạn tìm ra lỗi không quan trọng; việc nó có lỗi thực sự hay không mới quan trọng. Các PR không có một trong hai điều kiện trên sẽ bị đóng mà không được review, bất kể code có đúng đến đâu.

Đừng đoán xem cần tag ai. Hãy để biểu mẫu issue, nhãn/tự động hóa và `.github/CODEOWNERS` định tuyến công việc. Chỉ nhắc tên maintainer khi đường dẫn hoặc trách nhiệm được ghi chép trực tiếp liên quan và bạn cần quyết định; nếu không hãy dựa vào quy trình review thông thường. Với các bộ thay đổi phối hợp, hãy hỏi trong **#clawtributors** trước khi mở vượt quá giới hạn PR.

## Giới hạn PR

Chúng tôi giới hạn tối đa **20 PR đang mở cho mỗi tác giả**. Nếu vượt quá, nhãn `r: too-many-prs` sẽ được gắn và PR của bạn sẽ tự động đóng. Đây là giới hạn cứng.

Đối với các bộ thay đổi phối hợp thực sự cần hơn 20 PR, hãy tham gia kênh **#clawtributors** trên Discord và trao đổi với maintainer trước.

## Phụ thuộc mã nguồn (Source dependencies)

Chạy `pnpm install --frozen-lockfile` từ thư mục gốc workspace. Bản checkout mã nguồn sử dụng
trình liên kết cô lập (isolated linker) của pnpm, giữ phụ thuộc trong `node_modules/.pnpm` và liên kết
chúng vào từng gói workspace. Workspace ghim kho ảo dự án của pnpm,
nên thiết lập `virtualStoreType: global` cấp người dùng không áp dụng cho bản checkout mã nguồn;
bản build yêu cầu phụ thuộc nằm trong checkout. Trên các ổ macOS được hỗ trợ,
điều này cũng cho phép pnpm tái sử dụng APFS clone toàn bộ gói thay vì nhập từng tệp riêng lẻ.

Quá trình cài đặt cũng chuẩn bị các khai báo Kysely từ SQL schema trong `src/state`.
Các tệp sinh ra nằm trong thư mục bị bỏ qua `.artifacts/kysely/`; các entrypoint build, typecheck,
lint có nhận biết kiểu và test sẽ tự động làm mới chúng, kể cả sau khi cài đặt với
`--ignore-scripts`. Đầu vào không đổi sẽ tái sử dụng khai báo mà không ghi đè lại.
`pnpm db:kysely:check` kiểm tra phép chiếu schema và hợp đồng generator.
Lint thưa (sparse lint) cho core, script và root-test chỉ chuẩn bị các schema có sẵn và
gỡ khai báo cho các schema bị lược bỏ. Việc sinh mã nguồn thông thường, xác minh
và build ranh giới extension vẫn yêu cầu đầy đủ schema.

Hãy cung cấp cho mỗi bản checkout mã nguồn một bản cài đặt phụ thuộc vật lý riêng. Công cụ
không tự động liên kết `node_modules` bị thiếu sang bản checkout khác. Các bản cài mượn sẵn có
vẫn có thể phục vụ công cụ Node trực tiếp. `pnpm install` thông thường sẽ kiểm tra
`node_modules` ở gốc checkout, thư mục module gốc được cấu hình rõ ràng
và thư mục `.pnpm` của chúng trước khi đối chiếu, từ chối các liên kết mượn tại đó.
Hãy giữ nguyên bản gốc (donor) đó và tạo bản cài độc lập thay vì xóa
hoặc cài lại qua liên kết của nó. Các thư mục module đã cấp phát rõ ràng (hydrated) vẫn
được hỗ trợ khi liên kết workspace trỏ tới thư mục vật lý đã cấu hình.
Bước kiểm tra chấp nhận này chạy qua `pnpm:devPreinstall`; `--ignore-scripts` sẽ bỏ qua nó.
Bước kiểm tra không khóa đường dẫn trước việc thay thế đồng thời, không kiểm tra phụ thuộc của
từng gói workspace hay xác thực mọi thiết lập thư mục pnpm thay thế.

Khi cập nhật bản checkout trước đây dùng bố cục phẳng (hoisted layout), hãy dừng build, test và
watcher đang sử dụng phụ thuộc của bản checkout đó trước khi chạy lệnh cài đặt.
Không đổi linker khi các tiến trình khác đang dùng chung `node_modules`.
Khai báo phụ thuộc ngay trong gói import chúng; công cụ gốc và test
phải tự khai báo devDependencies thay vì dựa vào hoisting.

## Trước khi mở PR

- Sử dụng **Node 24.24.0+ LTS** hoặc **Node 26.15.1+** cho bản checkout mã nguồn. Node 24.16.0+ trên nhánh 24.x và 26.1.0+ cũng hoạt động với SQLite an toàn, nhưng sẽ cảnh báo thiếu bản vá bảo mật. Các bản Node cũ hơn có thể cắt ngắn dữ liệu đọc SQLite TEXT; Node 22, 23 và 25 không được hỗ trợ. Xem [hướng dẫn cài đặt Node](docs/install/node.md).
- Test cục bộ và `pnpm dev` sử dụng bản fork OpenClaw Bun được ghim. Xem [công cụ phát triển cục bộ](https://github.com/openclaw/openclaw/blob/main/contributing/reference/test/local.md#openclaw-bun-fork) để biết nền tảng được hỗ trợ, staging tự động, ghi đè runtime/công cụ và phương án dự phòng, cùng [lựa chọn runtime CI](https://github.com/openclaw/openclaw/blob/main/contributing/ci/pipeline.md#test-runtime-selection) cho chính sách CI.
- Kiểm thử cục bộ bằng phiên bản OpenClaw của bạn.
- Một yêu cầu sửa-và-merge (repair-and-land) rõ ràng từ maintainer bao gồm các quyết định nội bộ về lập lịch cơ sở dữ liệu, chấp nhận và vòng đời. Người triển khai chịu trách nhiệm thiết kế và xác minh. Cần chấp thuận thiết kế riêng khi thay đổi hợp đồng công khai, schema, tính bền vững (durability), lưu giữ (retention) hoặc quyền hạn; xem [điểm kiểm tra review schema cơ sở dữ liệu](docs/reference/database-schemas.md#review-checkpoint-for-material-changes).
- Dùng [PR template](.github/pull_request_template.md) làm hướng dẫn. Viết cho maintainer và người đóng góp chưa đọc diff. Giải thích vấn đề, nội dung đã thay đổi và ai bị ảnh hưởng. Chỉ đề cập sự đánh đổi (tradeoff) khi nó giúp người đọc hiểu quyết định.
- Chạy các kiểm tra liên quan trước khi gửi. Để kết quả thường lệ cho CI. Đính kèm quan sát, hạn chế hoặc ảnh chụp màn hình giúp người đọc đánh giá thay đổi. Không đưa chi tiết kho mã nguồn riêng tư, báo cáo review tự động và ghi chú quy trình nội bộ vào mô tả.

  Ví dụ chỉ dành cho nội bộ:
  - **Vấn đề được giải quyết** — Người vận hành bản phát hành phải mở từng log công việc để tìm gói bị lỗi.
  - **Nội dung thay đổi** — Bước kiểm tra phát hành giờ nêu tên gói bị lỗi ngay trong bản tóm tắt công việc.
  - **Tác động tới người dùng** — Người vận hành có thể mở thẳng log liên quan. Thay đổi không ảnh hưởng người dùng chạy OpenClaw.

- Khi review phát hiện thiếu ngữ cảnh, hãy cập nhật mô tả để người đọc sau này hiểu thay đổi mà không cần lần theo toàn bộ thảo luận.
- Giữ PR sẵn sàng để tiếp quản (takeover-ready): mở PR từ nhánh mà maintainer có thể push vào. Với PR từ fork, hãy bật tùy chọn **Allow edits by maintainers** trên GitHub để maintainer có thể hoàn tất bản sửa khẩn hoặc chuẩn bị merge khi cần. GitHub chỉ cung cấp tùy chọn này trên fork thuộc tài khoản cá nhân, vì vậy hãy mở PR từ fork cá nhân thay vì fork của tổ chức. Nếu GitHub hiển thị **Allow edits and access to secrets by maintainers**, chỉ bật khi bạn chấp nhận quyền truy cập workflow/secret đó và ghi rõ trong PR.
- Không chỉnh sửa chỉ mục `CHANGELOG.md` được sinh tự động hoặc các mục `CHANGELOG/**` và bản ghi đóng góp thuộc về phát hành trong các PR thông thường hoặc khi merge. Changelog ban đầu được sinh lúc phát hành từ các PR và commit đã merge; hãy giữ ngữ cảnh ghi chú phát hành trong thân PR hoặc thông điệp commit cho đến lúc đó. Các thay đổi công bố tài liệu phát hành tường minh tuân theo [quy trình release artifact](.agents/skills/openclaw-changelog-update/SKILL.md#post-release-docs-mirrors).
- Chạy test tập trung cho mã nguồn đã sửa (`pnpm test <file> --maxWorkers=1`) cùng typecheck, lint và format có mục tiêu. Build khi thay đổi ảnh hưởng đầu ra build hoặc ranh giới gói. Mở PR ở trạng thái ready khi các bản build bắt buộc và bằng chứng tập trung đã đạt; PR CI sẽ chạy toàn bộ bộ test. Khi không có năng lực build, hãy làm theo [chính sách bằng chứng draft/CI](.agents/skills/openclaw-testing/SKILL.md#proof-policy) trước khi công bố. Trạng thái draft không miễn trừ việc build.
- Khi thêm lệnh độc lập được duy trì hoặc tiến trình con nạp động, hãy giữ đồ thị Knip khớp với đường dẫn thực thi thật. Một lệnh được gọi bởi package script, workflow, kịch bản Docker hoặc tài liệu — hoặc tiến trình con chạy dạng spawned, preloaded hay worker entrypoint qua đường dẫn chính xác — là một mục Knip chính xác (`repositoryScriptEntries` trong `config/knip.config.ts` đối với script gốc của kho mã nguồn). Khi tiến trình con được tiếp cận qua cạnh module tính toán từ cha, hãy dùng phép chiếu consumer bắt nguồn từ mã nguồn hiện có sở hữu cạnh đó, chẳng hạn `config/knip-dynamic-consumers.mjs` cho script gốc; không khai báo tiến trình con làm root độc lập chỉ để tắt cảnh báo hay che giấu bằng ignore/wildcard. Chạy `pnpm deadcode:unused-files` trên đúng ứng viên; `pnpm check:changed` và [PR CI thông thường](contributing/ci/scope-and-routing/selection.md#pr-vs-hourly-vs-release) không chạy kiểm chứng tệp thừa này. Nếu các phát hiện sẵn có không liên quan làm bản quét tổng thể bị đỏ, hãy xác minh và báo cáo liệu đường dẫn của bạn có xuất hiện hay không thay vì gọi tổng thể là đạt.
- Sau khi PR CI thất bại, phân loại lỗi bằng `pnpm test:ci-failed <pr>`. Làm theo [xử lý lỗi CI](.agents/skills/openclaw-testing/SKILL.md#ci-failures) đối với host được phép, chạy lại có mục tiêu và lỗi tồn tại sẵn.
- Với các commit cục bộ lặp lại sau khi đã chạy kiểm chứng tương đương cho bề mặt bị ảnh hưởng, `git commit --no-verify` sẽ bỏ qua commit hook.
- Đối với thay đổi extension/plugin, chạy lane cục bộ nhanh trước:
  - `pnpm test:extension <extension-name>`
  - `pnpm test:extension --list` để xem id extension hợp lệ
  - Nếu bạn thay đổi bề mặt plugin hoặc kênh dùng chung, chạy `pnpm test:contracts`
  - Với công việc nhắm mục tiêu trên bề mặt dùng chung, dùng `pnpm test:contracts:channels` hoặc `pnpm test:contracts:plugins`
  - Các lệnh này cũng bao phủ các tệp integration/smoke dùng chung mà lane unit mặc định bỏ qua
  - Với thay đổi runtime rộng hơn, chọn các test tập trung bao phủ hợp đồng bị ảnh hưởng; PR CI chạy các lane rộng hơn (`pnpm test:extensions`, `pnpm test:channels`, hoặc `pnpm test`) trước khi land
- Nếu bạn thay đổi cách mã dùng chung import plugin đi kèm (bundled plugins), hãy chạy kiểm tra tương ứng:
  - `pnpm lint:plugins:no-extension-imports` cho import bundled-plugin trong `src/plugins/**` hoặc import Skill Workshop từ core, UI hoặc packages.
  - `node --import ./scripts/tsx.mjs scripts/check-test-helper-extension-import-boundary.mts --json` cho `test/helpers/**` và `src/channels/plugins/contracts/test-helpers/**`.
- Các test helper dùng chung phải sử dụng `src/test-utils/bundled-plugin-public-surface.ts` thay vì import đường dẫn tương đối `extensions/**`. Giữ deep mock cục bộ của plugin bên trong gói bundled plugin sở hữu nó.
- Review cục bộ được khuyến khích mạnh cho người đóng góp: dùng autoreview hoặc ClawSweeper cục bộ tùy chọn. Làm theo [lộ trình review cục bộ](https://github.com/openclaw/openclaw/blob/main/contributing/reference/pull-request-review-flow.md#local-review-before-a-pr) để biết cách thiết lập công khai, yêu cầu từ maintainer và bằng chứng review. Xử lý các phát hiện có thể hành động trước khi yêu cầu review.
- Không gửi PR chỉ tái cấu trúc mã nguồn (refactor-only) trừ khi maintainer yêu cầu rõ ràng cho bản sửa hoặc sản phẩm bàn giao đang hoạt động.
- Không gửi bản sửa test hoặc cấu hình CI cho các lỗi đã đỏ sẵn trên `main` CI. Nếu lỗi đã hiển thị trong [các lượt chạy CI nhánh main](https://github.com/openclaw/openclaw/actions), đó là vấn đề đã biết mà đội ngũ Maintainer đang theo dõi và PR chỉ xử lý lỗi đó sẽ tự động bị đóng. Nếu bạn phát hiện hồi quy _mới_ chưa xuất hiện trên main CI, hãy báo cáo thành issue trước.
- Không gửi PR chỉ sửa test nhằm làm xanh các lỗi `main` CI đã biết. Thay đổi test được chấp nhận khi cần để xác thực bản sửa lỗi mới hoặc bao phủ hành vi mới trong cùng PR.
- Kiểm tra đảm bảo các bài kiểm tra CI đều đạt.
- Giữ PR tập trung (một việc trên mỗi PR; không trộn các mối quan tâm không liên quan).
- Mô tả rõ làm gì & tại sao.
- **Giúp thay đổi giao diện dễ review** — làm theo [tiêu chuẩn bằng chứng hình ảnh PR](.agents/skills/openclaw-pr-maintainer/references/media.md#pr-visual-proof) để cung cấp so sánh trước/sau rõ ràng và có chú thích cho web hoặc native UI bị ảnh hưởng.
- Sử dụng chính tả và ngữ pháp tiếng Anh Mỹ trong mã nguồn, comment, tài liệu và chuỗi giao diện.

## Thay đổi nhạy cảm về bảo mật

Các thay đổi đối với xác thực, thông tin đăng nhập, xử lý bí mật (secret), sandbox hoặc quyền thực thi
sẽ nhận thông báo review bảo mật kèm danh sách tệp bị ảnh hưởng và hướng dẫn review.
Đối với thay đổi sản phẩm nhạy cảm, tác giả PR có tài khoản người dùng GitHub và
quyền `maintain` hoặc `admin` trên kho mã nguồn không cần phê duyệt bảo mật bổ sung.
Tác giả khác cần bình luận lệnh từ người dùng có một trong hai vai trò đó. Thay đổi phụ thuộc (dependency)
thường yêu cầu quản trị viên kho mã nguồn hoặc thành viên đang hoạt động của
`@openclaw/openclaw-secops`, với tư cách tác giả PR hoặc người phê duyệt lệnh:

- `/allow-security-sensitive-change` cho các thay đổi sản phẩm nhạy cảm.
- `/allow-dependencies-change` từ admin kho mã nguồn hoặc thành viên SecOps cho thay đổi phụ thuộc cần phê duyệt.

Tác giả có quyền Maintain cũng đủ điều kiện khi mọi chỉnh sửa nhạy cảm về phụ thuộc chỉ cập nhật, xóa
hoặc tái sử dụng phụ thuộc trực tiếp hiện có, cập nhật phiên bản override hiện có của workspace,
xóa patch, cập nhật lockfile đi kèm hoặc căn chỉnh phiên bản release-manifest.
Việc tái sử dụng có thể vượt qua các manifest và mục phụ thuộc hiện có khi cùng một gói và nguồn đã khai báo
tồn tại ở PR merge base. Bộ chọn override và nguồn gói phải giữ nguyên. Xóa patch phải bảo toàn các đăng ký còn giữ lại
và có thể xóa tệp patch không còn được tham chiếu.
Gói mới, thêm/xóa override hoặc thay đổi bộ chọn, đổi nguồn phụ thuộc, thêm/sửa patch và các thay đổi chính sách workspace khác vẫn yêu cầu
phê duyệt từ admin hoặc SecOps.
Tất cả phiên bản của gói `@openclaw/*` được kiểm soát đều được miễn thời gian chờ phát hành (release-age cooldown); phụ thuộc bên thứ ba vẫn giữ nguyên. Miễn trừ này không cho phép
người bình luận quyền Maintain phê duyệt phụ thuộc của tác giả khác. Xem
[phạm vi review phụ thuộc chính xác](https://github.com/openclaw/openclaw/blob/main/contributing/ci/pipeline.md#security-review-checks).

Chờ thông báo bảo vệ hiển thị commit PR hiện tại, sau đó đăng lệnh áp dụng trên một dòng riêng trong bình luận PR mới. Chỉ dùng các dòng lệnh trong bình luận đó.
Nếu cả hai lớp bảo vệ đều yêu cầu phê duyệt, hãy đăng cả hai lệnh trên các dòng riêng trong một bình luận.
Lần push sau yêu cầu bình luận mới sau khi thông báo cập nhật. Chỉnh sửa bình luận cũ không cấp phê duyệt mới. Xóa bình luận hoặc xóa lệnh sẽ thu hồi phê duyệt của lệnh đó. Các lượt **Approve** thông thường và nhãn trên GitHub không đáp ứng yêu cầu lệnh này.

Cập nhật PR, sự kiện bình luận phê duyệt và hoàn tất CI sẽ tự động chạy review bảo mật. Bình luận phê duyệt cập nhật kết quả review mà không chạy lại bộ test. Thiếu phê duyệt sẽ làm kiểm tra thất bại. Tự động hóa dùng tài khoản người dùng GitHub tuân theo cùng quy tắc thẩm quyền; danh tính bot GitHub App không đủ điều kiện.
Các PR đang mở nhắm cùng nhánh phải có head commit khác nhau. GitHub chia sẻ trạng thái commit giữa các PR nên trùng head sẽ chặn phê duyệt bảo mật. Hãy đóng PR trùng hoặc push commit khác biệt; review bảo mật sẽ tự động đánh giá lại.

Tài liệu [chính sách review bảo mật](.github/security-review-policy.yml) dễ đọc liệt kê các danh mục sản phẩm nhạy cảm, hướng dẫn review, ngoại lệ và đường dẫn phụ thuộc. Thay đổi danh mục đó yêu cầu phê duyệt của SecOps.

Chính sách bảo mật, CodeQL và các tệp thực thi review bảo mật được liệt kê trong
[CODEOWNERS](.github/CODEOWNERS) yêu cầu phê duyệt độc lập từ
`@openclaw/openclaw-secops`, kể cả trên PR do maintainer viết. Phê duyệt của maintainer với mã sản phẩm không thay thế yêu cầu code-owner đó.
Các yêu cầu review dự án thông thường và release-owner vẫn áp dụng.
Cơ chế vượt qua CI hiện có của maintainer có thể ghi đè việc thiếu phê duyệt lệnh nhưng không vượt qua yêu cầu review code-owner riêng biệt.

Xem [kiểm tra review bảo mật](https://github.com/openclaw/openclaw/blob/main/contributing/ci/pipeline.md#security-review-checks)
để biết hành vi kiểm tra và thiết lập thực thi.

## Commit hook cục bộ

`pnpm format` và hook định dạng dùng chung [bộ chọn công cụ phát triển cục bộ](https://github.com/openclaw/openclaw/blob/main/contributing/reference/test/local.md#openclaw-bun-fork).
Dùng `OPENCLAW_FORMAT_TOOL=oxfmt pnpm format` để ép dùng oxfmt. Tài liệu liên kết
bao gồm bản fork được ghim, nền tảng hỗ trợ, ghi đè, dự phòng và tính tương đồng với CI.
Các bộ định dạng artifact chuyên dụng được liệt kê trong [danh mục caller định dạng](scripts/README.md#formatting-and-lint-selection).

Bên ngoài CI, thiết lập `pnpm install` thông thường sẽ bật hook định dạng pre-commit của kho mã nguồn khi `core.hooksPath` chưa được đặt. Các lựa chọn hook hiện có, kể cả giá trị rỗng tường minh, đều được giữ nguyên. Git giới hạn việc khởi tạo trong bản checkout hiện tại. Với nhiều worktree, thiết lập tự động yêu cầu `extensions.worktreeConfig`; nếu không Git sẽ báo cảnh báo và cài đặt vẫn tiếp tục mà không đổi thiết lập hook. Chủ kho mã nguồn có thể bật cấu hình theo từng worktree theo [hướng dẫn cấu hình của Git](https://git-scm.com/docs/git-worktree#_configuration_file).

Trình bảo vệ nội dung tùy chọn của hook đọc một tệp UTF-8 riêng tư được chọn bởi
thiết lập Git gốc `hooks.blockedLiteralsFile`. Đặt mỗi chuỗi literal trên một dòng không rỗng trong một tệp nằm ngoài checkout, chẳng hạn
`~/.config/openclaw/blocked-literals.txt`, sau đó cấu hình bản checkout này:

```bash
git config --local hooks.blockedLiteralsFile "$HOME/.config/openclaw/blocked-literals.txt"

Metadata của Git là một vị trí không theo dõi (untracked) an toàn khác cho tệp riêng tư. Không bao giờ đưa nội dung quy tắc riêng tư vào tệp được theo dõi hoặc PR. Khi không cấu hình, trình bảo vệ nội dung sẽ tắt và việc định dạng chạy bình thường; đường dẫn rỗng đã cấu hình hoặc tệp bị thiếu, không đọc được, rỗng hoặc không hợp lệ sẽ chặn commit.
Khi được cấu hình, trình bảo vệ sẽ kiểm tra các chuỗi con literal phân biệt hoa thường trước khi định dạng và kiểm tra lại sau khi định dạng đưa tệp vào stage. Mỗi lần quét kiểm tra toàn bộ nội dung đã stage của các tệp thêm mới, sửa đổi và đổi kiểu (type-changed), gồm cả đích đổi tên và các dòng không đổi trong tệp bị sửa. Tài liệu, test, tệp sinh tự động và tệp nhị phân đều nằm trong diện kiểm tra; không có tệp theo dõi nào được miễn trừ.
Nếu hook chặn commit, hãy xóa nội dung trùng khớp và stage lại các tệp được báo cáo. Tệp lịch sử không đổi và thao tác xóa không bị quét. Nội dung submodule và đích symlink không bị tìm kiếm. Đây là biện pháp bảo vệ cục bộ, không phải thực thi phía CI hay máy chủ: việc bỏ qua hoặc tắt hook cũng sẽ bỏ qua kiểm tra này.
Các cuộc thảo luận Review thuộc quyền sở hữu của tác giả
Sau khi PR của bạn nhận phản hồi từ Barnacle, ClawSweeper hoặc maintainer, hãy đọc luồng review pull request để biết cách diễn giải các bước thăng hạng (rank-up), hướng dẫn bằng chứng, yêu cầu review lại và theo dõi thảo luận review.
Control UI
Control UI sử dụng Solid 2 và các primitive gốc, không dùng Lit hay các trường phản ứng dựa trên decorator. Trước khi sửa mã UI, hãy đọc hướng dẫn Control UI và kỹ năng Solid để nắm các mẫu hiện tại và yêu cầu xác thực.
Chào đón các PR do AI/Vibe-Code thực hiện! 🤖
Xây dựng bằng Codex, Claude hay công cụ AI khác? Chào mừng bạn! Không bắt buộc gắn nhãn hay tiết lộ có sử dụng AI.
Trước khi gửi:
 * [ ] Chạy các kiểm tra liên quan và giải thích mọi hạn chế ảnh hưởng tới thay đổi.
 * [ ] Xác nhận bạn hiểu rõ mã nguồn làm gì.
 * [ ] Làm theo lộ trình review cục bộ, xử lý các phát hiện có thể hành động và ghi lại kết quả hoặc khoảng trống do thiếu công cụ.
 * [ ] Làm theo luồng review pull request sau khi nhận phản hồi từ Barnacle, ClawSweeper hoặc maintainer.
PR do AI tạo là công dân hạng nhất tại đây và tuân theo cùng tiêu chuẩn chất lượng và review như mọi PR khác.
Trọng tâm hiện tại & Lộ trình 🗺
Hiện chúng tôi đang ưu tiên:
 * Độ ổn định (Stability): Sửa các trường hợp biên trong kết nối kênh (WhatsApp/Telegram).
 * Trải nghiệm người dùng (UX): Cải thiện trình hướng dẫn onboarding và thông báo lỗi.
 * Kỹ năng (Skills): Đối với đóng góp kỹ năng, hãy truy cập ClawHub — trung tâm cộng đồng cho các kỹ năng OpenClaw.
 * Hiệu năng (Performance): Tối ưu mức sử dụng token và logic nén ngữ cảnh (compaction).
Hãy kiểm tra GitHub Issues để tìm các nhãn
"good first issue".
Nếu không có issue nào mở, hãy chọn một issue tài liệu hoặc lỗi nhỏ và để lại bình luận ngắn cho biết bạn muốn đảm nhận nó.
Đội ngũ duy trì (Maintainers)
Chúng tôi đang mở rộng có chọn lọc đội ngũ maintainer.
Nếu bạn là người đóng góp giàu kinh nghiệm muốn giúp định hình hướng đi của OpenClaw — dù qua mã nguồn, tài liệu hay cộng đồng — chúng tôi rất muốn lắng nghe bạn.
Làm maintainer là một trách nhiệm, không phải danh hiệu danh dự. Chúng tôi kỳ vọng sự tham gia tích cực, nhất quán — phân loại issue, review PR và giúp đẩy dự án tiến về phía trước.
Vẫn quan tâm? Hãy gửi email tới contributing@openclaw.ai kèm theo:
 * Liên kết các PR của bạn trên OpenClaw (nếu chưa có, hãy bắt đầu từ đó trước)
 * Liên kết các dự án mã nguồn mở bạn duy trì hoặc đóng góp tích cực
 * Tài khoản GitHub, Discord và X/Twitter của bạn
 * Giới thiệu ngắn: nền tảng, kinh nghiệm và lĩnh vực quan tâm
 * Ngôn ngữ bạn sử dụng và nơi bạn đang sinh sống
 * Thời gian thực tế bạn có thể cam kết
Chúng tôi chào đón mọi kỹ năng — kỹ thuật, tài liệu, quản lý cộng đồng và nhiều hơn nữa.
Chúng tôi xem xét kỹ lưỡng từng đơn đăng ký do chính con người viết và bổ sung maintainer chậm rãi, cẩn trọng.
Vui lòng chờ vài tuần để nhận phản hồi.
Báo cáo lỗ hổng bảo mật
Chúng tôi xem trọng các báo cáo bảo mật. Hãy báo cáo lỗ hổng trực tiếp cho kho mã nguồn nơi xảy ra sự cố:
 * Core CLI và gateway — openclaw/openclaw
 * Ứng dụng desktop macOS — openclaw/openclaw (apps/macos)
 * Ứng dụng iOS — openclaw/openclaw (apps/ios)
 * Ứng dụng Android — openclaw/openclaw (apps/android)
 * ClawHub — openclaw/clawhub
Đối với các sự cố không thuộc kho mã nguồn cụ thể hoặc nếu không chắc chắn, hãy gửi email tới security@openclaw.ai và chúng tôi sẽ chuyển tiếp.
Nội dung bắt buộc trong báo cáo
 * Tiêu đề (Title)
 * Đánh giá mức độ nghiêm trọng (Severity Assessment)
 * Tác động (Impact)
 * Thành phần bị ảnh hưởng (Affected Component)
 * Tái hiện kỹ thuật (Technical Reproduction)
 * Tác động đã chứng minh (Demonstrated Impact)
 * Môi trường (Environment)
 * Khuyến nghị khắc phục (Remediation Advice)
Các báo cáo thiếu các bước tái hiện, tác động đã chứng minh và khuyến nghị khắc phục sẽ bị hạ mức độ ưu tiên. Do số lượng lớn kết quả từ công cụ quét AI, chúng tôi cần những báo cáo đã được nhà nghiên cứu tự kiểm chứng và hiểu rõ.

