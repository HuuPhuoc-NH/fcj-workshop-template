---
title: "EC2, EBS, Elastic IP và SSM Runtime"
weight: 13
chapter: false
pre: " <b> 5.13. </b> "
---

# EC2, EBS, Elastic IP và SSM Runtime

Phần này ghi lại O3: EC2 runtime, root EBS mã hóa, Elastic IP tĩnh, kết nối SSM Session Manager và instance profile theo least privilege.

- **EC2:** `aem-exammaker-ec2`, loại máy `t4g.small`, đang chạy trong public subnet và health check đạt.
- **Storage:** root EBS gp3 được mã hóa, 30 GiB, gắn tại `/dev/xvda`.
- **Quản trị:** node đã được quản lý và online trong Systems Manager Fleet Manager, nên không cần SSH.
- **IAM:** role của instance được EC2 tin cậy và có các policy runtime/read cho SQS, Bedrock, SSM, Cognito và Parameter Store.

![EC2 instance đang chạy](/fcj-workshop-template/images/5.13_1-ec2-instance.png)

*Hình 5.13-1. EC2 project với địa chỉ public và private.*

Các ảnh EC2, EBS, Elastic IP, SSM và IAM còn lại đã được kiểm tra trong phiên xác minh AWS. Runbook là `docs/aws-o3-ec2-ssm.md`; trang này không công khai secret, credential hoặc ARN đầy đủ.
