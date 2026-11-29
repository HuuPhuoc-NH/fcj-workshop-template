---
title: "Blog 1"
date: 2026-11-29
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# AWS CONTINUUM CHO LỖ HỔNG MÃ NGUỒN

AWS Continuum for code vulnerabilities là dịch vụ hỗ trợ phát hiện, xác thực, ưu tiên và đề xuất cách khắc phục các lỗ hổng mã nguồn. Continuum không chỉ đưa ra danh sách cảnh báo mà còn kết hợp mã nguồn với ngữ cảnh môi trường AWS để đánh giá lỗ hổng nào thực sự có thể khai thác và có ảnh hưởng lớn đến hệ thống.

## Vì sao cần AWS Continuum?

Trong một dự án thực tế, các công cụ quét bảo mật có thể tạo ra rất nhiều findings. Nếu chỉ xử lý theo mức độ nghiêm trọng của scanner, đội ngũ dễ tốn thời gian cho cảnh báo ít ảnh hưởng trong khi bỏ sót rủi ro nằm gần dữ liệu hoặc dịch vụ quan trọng. Continuum bổ sung ngữ cảnh về tài nguyên, danh tính, kết nối mạng và đường đi tấn công để giúp nhóm tập trung vào vấn đề có giá trị nhất.

## Quy trình hoạt động

1. Kết nối mã nguồn từ GitHub, GitLab hoặc Amazon S3.
2. Tạo environment để xác định phạm vi mã nguồn và ngữ cảnh cần phân tích.
3. Quét mã nguồn và thu thập các finding có khả năng là lỗ hổng.
4. Phân tích code path, cấu hình và môi trường để xác định mức độ khai thác thực tế.
5. Tạo issue có bằng chứng, mức độ ảnh hưởng, blast radius và hướng khắc phục.
6. Sinh patch hoặc pull request để đội ngũ kiểm tra, chạy test và phê duyệt trước khi merge.

## Các thành phần chính

### Code integrations

Code integration là kết nối giữa Continuum và nguồn mã. Mã nguồn có thể được kết nối từ GitHub hoặc Amazon S3. Việc tách integration khỏi environment giúp một nguồn mã được quản lý và tái sử dụng trong phạm vi phân tích phù hợp.

### Environments

Environment gom mã nguồn, cấu hình quét và ngữ cảnh của một ứng dụng. Mỗi environment có trạng thái theo dõi, tần suất scan và danh sách issues/findings riêng. Đây là nơi nhóm xem tiến trình từ lúc quét đến khi lỗ hổng được xử lý.

### AWS collector

AWS collector thu thập ngữ cảnh từ tài khoản AWS, chẳng hạn tài nguyên, cấu hình mạng và mối quan hệ giữa các identity. Nhờ đó Continuum có thể đánh giá một đường dẫn lỗ hổng có thật sự tiếp cận được tài nguyên nhạy cảm hay không.

## Phân biệt findings và issues

Finding là kết quả ban đầu do scanner phát hiện. Sau khi Continuum kiểm tra khả năng khai thác và tác động trong môi trường, finding phù hợp có thể được nâng thành issue. Issue chứa nhiều thông tin hơn như severity, evidence, exploitability, impact và remediation.

Việc phân biệt hai khái niệm này giúp nhóm không xem mọi cảnh báo là một sự cố nghiêm trọng. Nhóm có thể ưu tiên những issue đã được xác nhận và có attack path rõ ràng.

## Proof và risk assessment

Trong phần chi tiết issue, Continuum hiển thị proof và risk assessment. Proof cho biết hệ thống dựa vào phân tích mã nguồn hoặc quá trình xác thực nào để đưa ra kết luận. Risk assessment trình bày exploitability, likelihood, impact, validation status và phạm vi ảnh hưởng.

## Remediation qua pull request

Khi tìm được hướng sửa, Continuum có thể tạo patch và mở pull request trong repository được kết nối. Pull request có thể bao gồm thay đổi dependency, chỉnh sửa code hoặc thay đổi cấu hình. Tuy nhiên, patch được tạo không đồng nghĩa lỗ hổng đã được xử lý hoàn toàn.

Đội ngũ vẫn cần xem diff, kiểm tra test, đánh giá tác động và merge theo quy trình của dự án. Cách làm này giữ quyết định cuối cùng ở con người nhưng giảm đáng kể thời gian từ phát hiện đến khắc phục.

## Kết luận

AWS Continuum giúp chuyển quy trình bảo mật từ việc xử lý thủ công một danh sách cảnh báo sang một vòng lặp có ngữ cảnh: discover, prioritize, validate và remediate. Điều quan trọng em rút ra là bảo mật không nên tách rời khỏi kiến trúc và vận hành. Một lỗ hổng chỉ có thể được đánh giá đúng khi đặt trong mối quan hệ với code, identity, network và tài nguyên mà ứng dụng đang sử dụng.

## Hình ảnh minh họa

<figure style="text-align: center;">
<img src="/fcj-workshop-template/images/blogs/blog1-01.jpg" alt="AWS Continuum Code vulnerabilities overview" style="width: 100%; max-width: 1100px; height: auto;">
<figcaption>Hình 1: Trang tổng quan Code vulnerabilities của AWS Continuum.</figcaption>
</figure>

<figure style="text-align: center;">
<img src="/fcj-workshop-template/images/blogs/blog1-02.jpg" alt="AWS Continuum environment overview" style="width: 100%; max-width: 1100px; height: auto;">
<figcaption>Hình 2: Environment và trạng thái theo dõi.</figcaption>
</figure>

<figure style="text-align: center;">
<img src="/fcj-workshop-template/images/blogs/blog1-03a.jpg" alt="AWS Continuum issue details part 1" style="width: 100%; max-width: 1100px; height: auto; display: block;">
<img src="/fcj-workshop-template/images/blogs/blog1-03b.jpg" alt="AWS Continuum issue details part 2" style="width: 100%; max-width: 1100px; height: auto; display: block;">
<img src="/fcj-workshop-template/images/blogs/blog1-03c.jpg" alt="AWS Continuum issue details part 3" style="width: 100%; max-width: 1100px; height: auto; display: block;">
<figcaption>Hình 3: Chi tiết issue, bằng chứng phân tích và remediation; ba ảnh liên tiếp thuộc cùng một hình chụp.</figcaption>
</figure>

<figure style="text-align: center;">
<img src="/fcj-workshop-template/images/blogs/blog1-04.jpg" alt="AWS Continuum findings list" style="width: 100%; max-width: 1100px; height: auto;">
<figcaption>Hình 4: Danh sách findings được Continuum ghi nhận.</figcaption>
</figure>

## Link tham khảo

- [AWS Continuum for code vulnerabilities](https://docs.aws.amazon.com/continuum/latest/userguide/code-vulnerabilities.html)
- [Getting started with code vulnerabilities](https://docs.aws.amazon.com/continuum/latest/userguide/cv-getting-started.html)
