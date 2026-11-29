---
title: "Blog 2: Introducing AI Exam Maker"
date: 2026-11-29
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# GIỚI THIỆU AI EXAM MAKER: TẠO CÂU HỎI CÓ HỖ TRỢ AI VÀ QUẢN LÝ ĐỀ THI TRÊN AWS

## Giới thiệu

AI Exam Maker là nền tảng web hỗ trợ nhà trường tạo, quản lý và sử dụng ngân hàng câu hỏi, đề thi. Hệ thống phục vụ nhiều nhóm người dùng như quản trị viên, nhân sự phụ trách bộ môn và giáo viên. Bên cạnh các chức năng quản lý câu hỏi thông thường, hệ thống còn có thể tiếp nhận yêu cầu tạo câu hỏi bằng AI dưới dạng job chạy nền. Nhờ vậy người dùng không phải giữ một request HTTP mở trong suốt thời gian Amazon Bedrock xử lý.

Kiến trúc được tách thành các lớp frontend, API nghiệp vụ, cơ sở dữ liệu, xử lý bất đồng bộ và giám sát. Cách chia này giúp từng thành phần dễ triển khai, bảo mật, theo dõi và cải tiến độc lập.

<figure style="text-align: center;">
<img src="/fcj-workshop-template/images/blogs/blog2-architecture.jpg" alt="Kiến trúc hệ thống AI Exam Maker trên AWS" style="width: 100%; max-width: 1200px; height: auto;">
<figcaption>Hình 1: Kiến trúc tổng thể của hệ thống AI Exam Maker trên AWS.</figcaption>
</figure>

## Mục tiêu của kiến trúc

Thiết kế tập trung vào các mục tiêu sau:

- Cung cấp giao diện web để người dùng truy cập hệ thống.
- Xác thực người dùng bằng Amazon Cognito và kiểm tra quyền ở backend.
- Lưu dữ liệu nghiệp vụ có cấu trúc bằng PostgreSQL trên Amazon RDS.
- Xử lý yêu cầu tạo câu hỏi bằng AI dưới dạng job bất đồng bộ để API vẫn phản hồi nhanh.
- Triển khai frontend tĩnh trên Amazon S3 và phân phối qua CloudFront.
- Chạy API và worker trên Amazon EC2, sử dụng IAM role thay vì access key lâu dài.
- Thu thập log, metric và cảnh báo để nhóm có thể quan sát, xử lý sự cố.

## Luồng request tổng quát

Khi người dùng mở ứng dụng, frontend được phân phối từ bucket S3 thông qua CloudFront. Người dùng đăng nhập bằng Cognito User Pool. Sau khi xác thực thành công, Cognito trả token về frontend và frontend gửi access token kèm theo các request đến backend API.

Backend kiểm tra token, quyền và trạng thái tài khoản trước khi thực hiện nghiệp vụ. Với thao tác ngắn, API đọc hoặc cập nhật dữ liệu trong RDS rồi trả kết quả. Với thao tác tạo câu hỏi bằng AI, API tạo một job và gửi message vào Amazon SQS. Request có thể trả về sớm với mã job, còn worker sẽ hoàn thành phần xử lý ở phía sau.

## Phân phối frontend bằng Amazon S3 và CloudFront

Frontend được build thành các file HTML, CSS, JavaScript và những tài nguyên tĩnh khác. Các file release được upload lên Amazon S3. CloudFront đóng vai trò lớp phân phối công khai, hỗ trợ cache và đưa nội dung đến người dùng thông qua các edge location.

Cách tổ chức này tách frontend khỏi máy chủ API. Nhóm có thể phát hành phiên bản frontend mà không cần build lại backend, trong khi CloudFront cung cấp một địa chỉ truy cập thống nhất cho ứng dụng. GitHub Actions đảm nhiệm việc build frontend và đưa các file release lên S3.

## Xác thực người dùng bằng Amazon Cognito

Amazon Cognito cung cấp user directory và quy trình đăng nhập. Người dùng đăng nhập bằng Cognito User Pool, sau đó frontend nhận token để gửi các request đã xác thực đến API.

Backend không chỉ kiểm tra token có tồn tại. Backend còn kiểm tra issuer, client identifier, thời hạn và loại token. Sau đó hệ thống tra cứu quyền thực tế và trạng thái tài khoản trong database. Cách kiểm tra hai lớp này cho phép ứng dụng khóa tài khoản hoặc thay đổi quyền mà không xem token là nguồn duy nhất quyết định quyền hạn.

## Backend API trên Amazon EC2

Backend API chạy trên một EC2 instance và cung cấp các endpoint cho quản lý người dùng, môn học, danh mục, câu hỏi, đề thi, AI job và các nghiệp vụ khác. API là điểm điều phối chính giữa frontend, database, queue và dịch vụ AI của AWS.

EC2 sử dụng instance profile và IAM permissions để truy cập các tài nguyên AWS cần thiết. Nhờ vậy hệ thống không phải đặt access key cố định trong source code hay file cấu hình của máy chủ. Backend chỉ có thể gọi những dịch vụ nằm trong quyền của role được gán cho nó.

## Lớp dữ liệu PostgreSQL trên Amazon RDS

Amazon RDS for PostgreSQL lưu trữ dữ liệu có cấu trúc của ứng dụng. Các nhóm dữ liệu tiêu biểu gồm người dùng, role, permission, môn học, ngân hàng câu hỏi, phiên bản đề, AI job và audit log.

Việc đặt PostgreSQL trên RDS thay vì cài trực tiếp trên EC2 tạo ra một ranh giới vận hành riêng cho database. Nhóm có thể quản lý backup, snapshot, bảo trì và phục hồi độc lập với quá trình deploy ứng dụng. API và worker cùng sử dụng database làm nguồn trạng thái nghiệp vụ bền vững.

## Xử lý bất đồng bộ bằng Amazon SQS và worker

Tạo câu hỏi bằng AI có thể mất nhiều thời gian hơn một request web thông thường. Để người dùng không phải chờ toàn bộ quy trình, API sử dụng luồng xử lý theo job:

1. Người dùng gửi yêu cầu tạo câu hỏi từ frontend.
2. API kiểm tra request, quyền, quota và tạo AI job ở trạng thái `Queued`.
3. API gửi message chứa mã job và các tham số cần thiết vào Amazon SQS.
4. Worker chạy trên EC2 nhận message và chuyển trạng thái job sang `Running`.
5. Worker gọi Amazon Bedrock, kiểm tra response và lưu câu hỏi nháp vào RDS.
6. Worker cập nhật job thành `Succeeded` hoặc `Failed`, đồng thời lưu thông tin lỗi nếu xử lý không thành công.
7. Frontend đọc trạng thái job và hiển thị kết quả để người dùng kiểm tra.

SQS tách request của người dùng khỏi phần xử lý dài. Queue có thể hấp thụ các đợt request tăng đột biến, còn cơ chế retry và xử lý lỗi giúp hạn chế mất job khi gặp sự cố tạm thời.

## Tạo câu hỏi bằng Amazon Bedrock

Worker sử dụng Amazon Bedrock để sinh nội dung câu hỏi nháp dựa trên yêu cầu của người dùng. Worker chịu trách nhiệm chuẩn bị prompt, chọn model đã được cho phép, xử lý response và ghi kết quả vào database.

Nội dung do AI sinh ra được xem là bản nháp chứ không tự động trở thành câu hỏi chính thức. Hệ thống lưu job và dữ liệu đã sinh để người dùng có thể xem, chỉnh sửa và phê duyệt theo quy trình nghiệp vụ. Cách làm này cũng tạo điểm kiểm soát chất lượng, chi phí và lỗi trong quá trình vận hành.

## Giám sát và cấu hình runtime

Amazon CloudWatch thu thập log và metric từ API, worker và các tài nguyên AWS. Những dữ liệu này giúp nhóm điều tra request lỗi, job chạy chậm, vấn đề queue và tình trạng của EC2.

Amazon SNS có thể gửi thông báo khi alarm bị kích hoạt, ví dụ khi heartbeat của worker hoặc một metric vận hành không còn đạt ngưỡng. Các cấu hình runtime nên được giữ bên ngoài source code, chẳng hạn dùng Parameter Store cho những giá trị cấu hình phù hợp. Điều này giảm nguy cơ commit thông tin theo môi trường hoặc dữ liệu nhạy cảm vào repository.

## Triển khai và bảo mật bằng GitHub Actions và IAM/OIDC

GitHub Actions được dùng để build và deploy frontend, backend. Workflow xác thực với AWS thông qua identity provider OIDC của GitHub rồi assume các IAM role riêng. Trust policy giới hạn role theo repository, branch và tên workflow để workflow không liên quan không thể sử dụng quyền deploy.

Frontend deployment role phục vụ việc đưa các file release frontend lên AWS, còn backend deployment role phục vụ artifact và các thao tác deploy backend. Việc tách role theo mục đích giúp tuân thủ nguyên tắc least privilege và dễ kiểm tra workflow nào đang có quyền truy cập tài nguyên nào.

## Vì sao kiến trúc này phù hợp với dự án

Kiến trúc phù hợp với từng loại workload của AI Exam Maker:

- File tĩnh được xử lý bởi S3 và CloudFront.
- Identity được xử lý bởi Cognito.
- Nghiệp vụ đồng bộ được xử lý bởi API chạy trên EC2.
- Trạng thái quan hệ bền vững được lưu trên RDS PostgreSQL.
- Tác vụ AI dài được xử lý bởi SQS, worker trên EC2 và Bedrock.
- Khả năng quan sát được cung cấp bởi CloudWatch và SNS.
- Quyền deploy được kiểm soát bởi IAM role và GitHub OIDC.

Nhờ tách rõ trách nhiệm, thay đổi ở một khu vực không bắt buộc phải thiết kế lại toàn bộ hệ thống. Ví dụ, frontend có thể phát hành độc lập, worker có thể khởi động lại mà không làm mất record job đã lưu, và nhóm có thể chụp snapshot RDS trước migration hoặc deployment có thay đổi schema.

## Kết luận

AI Exam Maker kết hợp các dịch vụ AWS thành kiến trúc nhiều lớp cho identity, phân phối frontend, xử lý API, lưu trữ dữ liệu, tạo câu hỏi AI bất đồng bộ và vận hành. Cognito bảo vệ truy cập, S3 và CloudFront phân phối frontend, EC2 chạy API và worker, RDS lưu trạng thái bền vững, SQS kết nối API với xử lý nền, còn Bedrock cung cấp khả năng sinh câu hỏi có hỗ trợ AI. CloudWatch, SNS, Parameter Store, IAM và GitHub OIDC hoàn thiện nền tảng giám sát và bảo mật.

Cấu trúc này giúp dự án có hướng triển khai rõ ràng, dễ kiểm soát và có thể mở rộng trong tương lai, đồng thời giữ cho các yêu cầu về bảo mật, độ tin cậy và khả năng bảo trì được thể hiện rõ trong thiết kế.
