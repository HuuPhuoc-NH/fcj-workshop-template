---
title: "EC2, EBS, Elastic IP và SSM Runtime"
weight: 13
chapter: false
pre: " <b> 5.13. </b> "
---

Phần này ghi lại O3: EC2 runtime, root EBS mã hóa, Elastic IP tĩnh, kết nối SSM Session Manager và instance profile theo least privilege.

Runtime được chọn nhỏ để phù hợp demo tiết kiệm chi phí. Các bước dưới đây nối compute instance, storage, network identity và quyền quản trị thành một chuỗi có thể kiểm tra.

## Bước 1: Kiểm tra EC2 runtime

- **EC2:** `aem-exammaker-ec2`, loại máy `t4g.small`, đang chạy trong public subnet và health check đạt.
- **Storage:** root EBS gp3 được mã hóa, 30 GiB, gắn tại `/dev/xvda`.
- **Quản trị:** node đã được quản lý và online trong Systems Manager Fleet Manager, nên không cần SSH.
- **IAM:** role của instance được EC2 tin cậy và có các policy runtime/read cho SQS, Bedrock, SSM, Cognito và Parameter Store.

![EC2 instance đang chạy](/fcj-workshop-template/images/5.13_1-ec2-instance.png)

*Hình 5.13-1. EC2 project với địa chỉ public và private.*

Instance `aem-exammaker-ec2` nằm tại `ap-southeast-1`. Console thể hiện loại `t4g.small`, trạng thái Running, health check đạt và private address dùng trong VPC.

![Tổng quan EC2 instance](/fcj-workshop-template/images/5.13_2-ec2-instance-overview.png)

*Hình 5.13-2. Tổng quan EC2 project đang ở trạng thái Running.*

## Bước 2: Kiểm tra EBS và network identity

Mở tab **Storage** của instance để xác nhận root volume gp3 30 GiB được mã hóa và gắn tại `/dev/xvda`. Sau đó vào **EC2 → Network & Security → Elastic IPs** để xác nhận Elastic IP của project vẫn gắn với instance.

![Tổng quan EBS volume](/fcj-workshop-template/images/5.13_3-ebs-volume.png)

*Hình 5.13-3. EBS volume gp3 30 GiB của project.*

## Bước 3: Kiểm tra quản trị không dùng SSH

Mở **Systems Manager → Fleet Manager → Managed nodes** và xác nhận `aem-exammaker-ec2` đang online. Dùng **Session Manager** thay vì mở inbound SSH; cách này giữ port 22 đóng và không cần private key dài hạn.

![SSM managed node](/fcj-workshop-template/images/5.13_4-ssm-managed-node.png)

*Hình 5.13-4. Systems Manager hiển thị một managed node cho runtime.*

## Bước 4: Kiểm tra instance profile least privilege

Trong **IAM → Roles**, mở `aem-exammaker-ec2-role`. Xác nhận trust relationship là EC2 service và policy chỉ phục vụ runtime của project. Không đưa secret, credential hoặc ARN đầy đủ vào ảnh hay commit.

Các ảnh EC2, EBS, Elastic IP, SSM và IAM còn lại đã được kiểm tra trong phiên xác minh AWS. Runbook là `docs/aws-o3-ec2-ssm.md`; trang này không công khai secret, credential hoặc ARN đầy đủ.

{{% notice tip %}}
Kết quả quan trọng không chỉ là instance đang chạy: instance phải truy cập được qua SSM, dùng storage mã hóa, có Elastic IP ổn định và không cần mở SSH.
{{% /notice %}}
