---
title: "EC2, EBS, Elastic IP và SSM Runtime"
weight: 9
chapter: false
pre: " <b> 5.9. </b> "
aliases:
  - /5-workshop/5.12-ec2-ssm-runtime/
  - /vi/5-workshop/5.12-ec2-ssm-runtime/
---

Phần này ghi lại O3: EC2 runtime nhỏ gọn, root EBS mã hóa, Elastic IP của project, truy cập bằng SSM Session Manager và instance profile theo least privilege.

Các bằng chứng được sắp xếp từ compute đến storage, network identity và quản trị. Chuỗi kiểm tra này cho thấy runtime có thể vận hành cho demo mà không cần mở SSH hoặc giữ private key dài hạn.

## Tổng quan bằng chứng runtime

| Tài nguyên | Cấu hình cần đạt | Cách kiểm tra |
| --- | --- | --- |
| EC2 | `aem-exammaker-ec2`, `t4g.small`, đang chạy | Trạng thái instance và health check |
| Root storage | gp3 mã hóa, 30 GiB, `/dev/xvda` | Storage tab / EBS volume |
| Network identity | Elastic IP của project tại `ap-southeast-1` | Elastic IP inventory |
| Quản trị | Managed node qua SSM, không inbound SSH | Systems Manager Fleet Manager |
| Quyền | Role tin cậy EC2, quyền theo project | IAM role và policy |

## Bước 1: Kiểm tra EC2 runtime

Mở **EC2 → Instances**, chọn `aem-exammaker-ec2` và xác nhận instance đang Running, health check đạt và loại máy là `t4g.small`. Private address dùng cho giao tiếp trong VPC; public/Elastic IP cung cấp endpoint ổn định cho demo.

![EC2 instance đang chạy](/fcj-workshop-template/images/5.12_1-ec2-instance.png)

*Hình 5.12-1. EC2 project đang ở trạng thái Running.*

Trong phần overview cần thấy public/private address, availability zone và identity của instance. Đây là bằng chứng runtime đã triển khai; credential và ARN đầy đủ không được đưa vào Workshop.

![Tổng quan EC2 instance](/fcj-workshop-template/images/5.12_2-ec2-instance-overview.png)

*Hình 5.12-2. Tổng quan EC2 với trạng thái runtime và địa chỉ mạng.*

## Bước 2: Kiểm tra EBS mã hóa

Từ tab **Storage** của instance, xác nhận root device là `/dev/xvda`, loại volume là `gp3`, dung lượng 30 GiB và encryption đã bật. Root storage mã hóa bảo vệ disk runtime mà không làm thay đổi quy trình deploy.

![Tổng quan EBS volume](/fcj-workshop-template/images/5.12_3-ebs-volume.png)

*Hình 5.12-3. Root EBS volume của project và các thiết lập storage.*

## Bước 3: Kiểm tra network identity tĩnh

Mở **EC2 → Network & Security → Elastic IPs** và xác nhận Elastic IP của project vẫn gắn với runtime. Địa chỉ ổn định giúp HTTPS endpoint không thay đổi khi restart instance trong lúc kiểm thử.

Bằng chứng public subnet và route table ở phần 5.11 bổ sung cho bước này: EC2 nằm ở public subnet, còn RDS chỉ cho phép truy cập từ security group của EC2.

## Bước 4: Kiểm tra quản trị không dùng SSH bằng SSM

Mở **Systems Manager → Fleet Manager → Managed nodes** và xác nhận `aem-exammaker-ec2` đang online. Dùng **Session Manager** cho phiên quản trị thay vì mở inbound TCP port 22.

![SSM managed node](/fcj-workshop-template/images/5.12_4-ssm-managed-node.png)

*Hình 5.12-4. Systems Manager hiển thị node của project đã được quản lý và online.*

## Bước 5: Kiểm tra instance profile

Trong **IAM → Roles**, mở `aem-exammaker-ec2-role`. Trust relationship phải là EC2 service; các quyền gắn kèm chỉ phục vụ runtime như SQS, Bedrock, SSM, Cognito và quyền đọc Parameter Store/S3 artifact của project.

Runbook nguồn là `docs/aws-o3-ec2-ssm.md`. Tiêu chí đạt cuối cùng là: instance khỏe, storage được mã hóa, Elastic IP ổn định, SSM online và không cần port 22.

{{% notice tip %}}
Kết quả quan trọng không chỉ là instance đang chạy: instance phải truy cập được qua SSM, dùng storage mã hóa, có public identity ổn định và không cần credential SSH dài hạn.
{{% /notice %}}
