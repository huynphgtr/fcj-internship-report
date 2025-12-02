---
title: "Amazon VPC and AWS Site-to-Site VPN Workshop"
weight: 4
chapter: false
pre: " <b> 1.1.4 </b> "
---

### Note: 
- Chưa test được connection
- Lỗi time out

### Youtube Video

[https://www.youtube.com/watch?v=O9Ac_vGHquM&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=25](https://www.youtube.com/watch?v=O9Ac_vGHquM&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=25)

### AMAZON VIRTUAL PRIVATE CLOUD
**1. Khái niệm chung về Subnet:**

- **Subnet** (lớp mạng con) là một phần của không gian mạng CIDR của VPC.
- **Mỗi subnet sẽ nằm trong một Availability Zone (AZ) cụ thể**.
- Không gian mạng của subnet phải là tập hợp con của không gian mạng CIDR của VPC ban đầu.
- Về bản chất, Public subnet và Private subnet **là như nhau**; sự khác biệt nằm ở **cách chúng ta cấu hình** chúng.

**2. Public Subnet:**

- **Mục đích**: Là subnet chứa các tài nguyên (máy chủ ảo) được phép **truy cập ra ngoài Internet**.
- **Điều kiện cấu hình để trở thành Public Subnet**:
    - **Internet Gateway (IGW)**: Cần tạo một Internet Gateway và gắn nó vào VPC của bạn. IGW là một thành phần do AWS quản lý, có khả năng mở rộng quy mô theo chiều ngang, cho phép các máy chủ trong VPC truy cập Internet mà không cần lo lắng về băng thông hay tính sẵn sàng.
    - **Bảng định tuyến tùy chỉnh (Custom Route Table)**:
        - Bạn phải tạo một Custom Route Table.
        - Bảng định tuyến này phải chứa một định tuyến dẫn tất cả lưu lượng đi ra ngoài (Destination `0.0.0.0/0`) tới Internet Gateway đã tạo.
        - Sau đó, bảng định tuyến này phải được **gán vào Public subnet**.
    - **Địa chỉ IP Public**: Các máy chủ ảo trong Public subnet muốn truy cập Internet cần phải được gán một **địa chỉ IP public** (thường là Elastic IP Address – EIP), một địa chỉ public IPv4 tĩnh, không thay đổi khi khởi động lại máy chủ.
- **Đặc điểm**:
    - Tài nguyên trong Public subnet có thể nhận kết nối trực tiếp từ Internet nếu được cấu hình phù hợp (ví dụ: mở cổng trên tường lửa).
    - Việc cấu hình Public subnet và Internet Gateway đơn giản hóa việc quản lý mạng so với môi trường truyền thống.

**3. Private Subnet:**

- **Mục đích**: Là subnet chứa các tài nguyên mà **không được phép truy cập trực tiếp từ Internet**, nhưng vẫn có thể cần truy cập ra ngoài Internet một chiều (ví dụ: để tải bản vá, gọi API bên ngoài).
- **Điều kiện cấu hình để trở thành Private Subnet (và cho phép truy cập Internet một chiều):**
    - **NAT Gateway (NGW)**: Cần tạo một NAT Gateway.
        - **NAT Gateway phải nằm trong một Public subnet**.
        - NAT Gateway chỉ chấp nhận kết nối chiều ra và không chấp nhận kết nối chiều vào trực tiếp từ Internet.
    - **Bảng định tuyến tùy chỉnh (Custom Route Table)**:
        - Bạn phải tạo một Custom Route Table riêng cho Private subnet.
        - Bảng định tuyến này phải chứa một định tuyến dẫn tất cả lưu lượng đi ra ngoài (Destination `0.0.0.0/0`) thông qua **NAT Gateway đã tạo**.
        - Sau đó, bảng định tuyến này phải được **gán vào Private subnet**.
    - **Yêu cầu khác**: Để NGW hoạt động, vẫn cần có một **Internet Gateway** trong VPC, vì lưu lượng từ NGW sẽ đi qua IGW để ra ngoài Internet.
- **Đặc điểm**:
    - Máy chủ trong Private subnet không có địa chỉ IP public trực tiếp.
    - Từ bên ngoài Internet, không thể kết nối trực tiếp vào các máy chủ trong Private subnet. Tuy nhiên, nếu một phiên làm việc (session) được khởi tạo từ bên trong Private subnet đi ra ngoài, dữ liệu từ bên ngoài có thể đi vào trong cùng một phiên đó.
    - Thường được sử dụng cho các máy chủ backend, cơ sở dữ liệu hoặc các ứng dụng nội bộ cần bảo mật cao hơn.

**Tóm tắt sự khác biệt chính:**

| Tính năng | Public Subnet | Private Subnet |
| --- | --- | --- |
| **Truy cập Internet** | Có thể truy cập ra ngoài và nhận kết nối từ Internet trực tiếp | Chỉ truy cập ra ngoài Internet một chiều |
| **Cần IP Public** | Các tài nguyên bên trong cần IP Public (EIP) | Các tài nguyên bên trong chỉ có IP Private |
| **Cần Internet Gateway** | Bảng định tuyến trỏ trực tiếp tới IGW | Lưu lượng đi ra ngoài cần qua NAT Gateway, rồi mới tới IGW |
| **Cần NAT Gateway** | Không bắt buộc | Bắt buộc nếu muốn truy cập Internet một chiều |
| **Vị trí NAT Gateway** | Không liên quan trực tiếp đến public subnet, nhưng NGW phải nằm trong một public subnet. | Bản thân subnet là private, nhưng lưu lượng đi ra sẽ được định tuyến qua NAT Gateway nằm ở một public subnet khác. |
| **Mức độ bảo mật** | Thường dùng cho các máy chủ công khai (web server) | Thường dùng cho các máy chủ backend, cơ sở dữ liệu cần cô lập và bảo mật cao |

### PEERING + DIRECT CONNECT + ELASTIC LOAD BALANCING

### **VPC Security and Multi-VPC features**

1. **Security Group (SG)**:

◦ Là một **tường lửa ảo có khả năng lưu giữ trạng thái (stateful)**, nghĩa là nếu truy cập vào được cho phép, thì chiều ra trong cùng phiên làm việc cũng tự động được phép mà không cần cấu hình riêng. Ví dụ, nếu bạn cho phép cổng 80 (HTTP) đi vào một web server, bạn không cần phải cấu hình chiều ra.

◦ Kiểm soát lưu lượng truy cập đến và đi cho các tài nguyên AWS trong một VPC.

◦ Có thể hạn chế theo giao thức, địa chỉ IP nguồn, cổng kết nối hoặc một Security Group khác.

◦ Đặc biệt, **chỉ cho phép tạo các quy tắc allow (cho phép)**, không hỗ trợ quy tắc `deny` (từ chối).

◦ Được áp dụng ở **mức card mạng ảo (Elastic Network Interface - ENI)**, không phải trực tiếp trên máy chủ ảo.

◦ Mặc định, một Security Group mới sẽ **chặn mọi truy cập đến (inbound) và cho phép mọi truy cập đi (outbound)**.

◦ Có thể cấu hình để chỉ cho phép các máy chủ trong một Security Group nhất định kết nối đến các tài nguyên khác (ví dụ: web server SG kết nối đến database SG), điều này hữu ích khi địa chỉ IP thay đổi (ví dụ do auto-scaling).

2. **Network Access Control List (NACL)**:

◦ Là một **tường lửa không lưu giữ trạng thái (stateless)**, nghĩa là bạn phải cấu hình các quy tắc cho cả chiều đến và chiều đi.

◦ Cũng hạn chế theo giao thức, địa chỉ nguồn, cổng kết nối.

◦ Được áp dụng ở **mức subnet**, do đó, thay đổi cấu hình NACL sẽ ảnh hưởng đến tất cả các tài nguyên (máy chủ ảo, cơ sở dữ liệu, v.v.) trong subnet đó. Điều này khác với Security Group chỉ ảnh hưởng đến tài nguyên được gán cụ thể.

◦ Mặc định, một NACL mới sẽ **cho phép mọi truy cập đến và đi**.

◦ Các quy tắc được đọc từ trên xuống dưới theo số thứ tự; quy tắc nào thỏa mãn trước sẽ được áp dụng. Nếu không có quy tắc nào khớp, truy cập sẽ bị từ chối (quy tắc từ chối cuối cùng - rule 1000 mặc định).

3. **VPC Flow Logs**:

◦ Là tính năng cho phép **nắm bắt thông tin về lưu lượng mạng** giữa các Elastic Network Interface (ENI) trong VPC.

◦ Các log này có thể được xuất bản lên CloudWatch Logs và Amazon S3.

◦ VPC Flow Logs chỉ ghi lại **thông tin metadata của gói tin** (như account ID, ENI ID, IP nguồn/đích, cổng nguồn/đích, protocol, số lượng packet, kích thước byte, thời gian, trạng thái accept/reject), **không ghi lại nội dung của gói tin**.

◦ Hữu ích cho việc giám sát mạng, phát hiện các cuộc tấn công mạng hoặc hành vi bất thường trong hệ thống.

4. **VPC Peering**:

◦ Tính năng giúp **kết nối trực tiếp hai hay nhiều VPC** với nhau, cho phép các tài nguyên bên trong các VPC liên lạc bằng địa chỉ IP riêng mà không cần thông qua Internet.

◦ Đây là một **kết nối 1-1** giữa hai VPC. Khi tạo kết nối peering, cần cấu hình thủ công bảng định tuyến (route table) cho từng subnet liên quan.

◦ **Không hỗ trợ định tuyến bắc cầu (transitive routing)**: nếu VPC A kết nối peering với B, và B kết nối peering với C, thì A không thể liên lạc trực tiếp với C thông qua B. Cần phải tạo kết nối peering riêng giữa A và C.

◦ **Không thể thiết lập nếu hai VPC có không gian địa chỉ IP trùng lặp (overlap IP address Space)**.

◦ Có thể kết nối các VPC nằm trong các vùng (region) hoặc tài khoản (account) AWS khác nhau.

◦ Trở nên rất phức tạp và khó quản lý khi có nhiều VPC (số lượng kết nối peering tăng theo cấp số nhân), ví dụ 30 VPC cần 435 kết nối.

5. **Transit Gateway (TGW)**:

◦ Là một giải pháp thay thế cho VPC Peering khi xử lý với **số lượng lớn VPC hoặc kiến trúc mạng phức tạp**.

◦ Hoạt động như một **Hub trung tâm** để kết nối nhiều VPC, cũng như môi trường mạng tại chỗ (on-premises).

◦ Giúp **đơn giản hóa mô hình mạng (topology)** và giảm sự phức tạp trong việc cấu hình bảng định tuyến.

◦ Được sử dụng bởi các tổ chức lớn.

◦ Sử dụng **Transit Gateway Attachment** để gắn vào các subnet của từng VPC cần kết nối. Mỗi Availability Zone (AZ) mà VPC có subnet cần kết nối sẽ cần một attachment.

◦ Tương tự VPC Peering, sau khi tạo Transit Gateway và các attachment, cần cấu hình bảng định tuyến để định hướng lưu lượng truy cập qua Transit Gateway.

# Overview

### Overview

This hands-on workshop guides you through the fundamentals of Amazon Virtual Private Cloud (Amazon VPC) and AWS Site-to-Site VPN connections. You’ll gain practical experience with core VPC concepts and features while building a complete networking environment from scratch.

**Security Note**

This workshop demonstrates secure connectivity between on-premises environments and AWS using industry-standard encryption protocols and AWS best practices for network security.

### Workshop Modules

1. [Introduction to Amazon VPC](https://000003.awsstudygroup.com/1-introduce/)
2. [Network Security with VPC Security Groups and Network ACLs](https://000003.awsstudygroup.com/2-firewallinvpc/)
3. [Environment Preparation](https://000003.awsstudygroup.com/3-prerequisite/)
4. [Deploying Amazon EC2 Instances](https://000003.awsstudygroup.com/4-createec2server/)
5. [Configuring AWS Site-to-Site VPN](https://000003.awsstudygroup.com/5-vpnsitetosite/)
6. [Resource Cleanup and Best Practices](https://000003.awsstudygroup.com/6-cleanup/)
7. [Infrastructure as Code Templates](https://000003.awsstudygroup.com/7-infrastructureascode/)

**Production-Ready Features**

This workshop now includes production-grade implementations including multi-AZ NAT Gateways, VPC Flow Logs, CloudWatch monitoring, Systems Manager Session Manager, and Infrastructure as Code templates for automated deployment.

**Pro Tip**

Throughout this workshop, you’ll learn techniques for designing secure, scalable VPC architectures that can be applied to your own production environments.

# Introduction to Amazon VPC

### Introduction to Amazon VPC

**What is Amazon VPC?**

- a service that lets you provision a logically isolated section of the AWS Cloud where you can launch AWS resources in a virtual network that you define.
- This virtual network closely resembles a traditional network that you’d operate in your own data center, with the benefits of using the scalable infrastructure of AWS.

### Key Capabilities

With Amazon VPC, you have complete control over your virtual networking environment, including:

- Selection of your own IP address range
- Creation of subnets
- Configuration of route tables and network gateways
- Implementation of both IPv4 and IPv6 for secure access to resources and applications

### VPC Architecture Fundamentals

**Security Note**

- Each VPC is logically isolated from other virtual networks in the AWS Cloud, providing a secure foundation for workloads running on AWS.
- VPCs are region-specific resources, meaning you can create multiple VPCs within a single AWS Region. Each VPC is identified by its unique IP address range (CIDR block), such as 10.0.0.0/16. Once created, a VPC’s primary CIDR block cannot be changed.
- VPC CIDR blocks can range from:
- As large as /16 (65,536 IP addresses)
- As small as /28 (16 IP addresses)

### VPC Evolution

Amazon VPC was introduced after Amazon EC2. For a period, AWS offered two networking platforms:

- EC2-Classic: A single, flat network shared by all AWS customers
- EC2-VPC: The current model with isolated virtual networks

As of December 2013, AWS exclusively supports EC2-VPC. Each AWS Region includes a default VPC with a default subnet using a CIDR block of 172.31.0.0/16.

💡 **Pro Tip**

While the default VPC is convenient for getting started quickly, creating custom VPCs allows for more precise network design and better security controls for production workloads.

---

**1. Subnet (Lớp mạng con)**

- **Subnet là một lớp mạng con**, một phần nhỏ hơn của không gian địa chỉ IP mà bạn đã định nghĩa cho VPC của mình.
- **Mỗi subnet sẽ nằm trong một Availability Zone (AZ) cụ thể**.
- Không gian mạng của subnet bắt buộc phải là **tập hợp con** của không gian mạng CIDR (Classless Inter-Domain Routing) của VPC ban đầu.
- Ví dụ, nếu một VPC được ví như một quận, thì một subnet có thể được ví như một phường trong quận đó.
- AWS sẽ **giữ lại năm địa chỉ IP** trong mỗi subnet để phục vụ cho các mục đích mạng nội bộ của AWS (ví dụ: địa chỉ network, broadcast, bộ định tuyến, DNS).
- Về bản chất, Public subnet và Private subnet là như nhau; **sự khác biệt nằm ở cách chúng ta cấu hình** chúng.

**2. Route Table (Bảng định tuyến)**

- **Route Table là tập hợp các quy tắc định tuyến (roots)** được sử dụng để xác định đường đi cho lưu lượng mạng bên trong VPC.
- Khi tạo một VPC, AWS sẽ tự động tạo một **Default Route Table**. Bảng định tuyến mặc định này không thể xóa và chỉ chứa một root duy nhất cho phép **tất cả các subnet trong VPC liên lạc với nhau**.
- Bạn có thể tạo các **Custom Route Table (bảng định tuyến tùy chỉnh)** để định nghĩa các đường đi khác cho lưu lượng truy cập.
- Các bảng định tuyến này sẽ được **gán vào các subnet** để điều khiển lưu lượng đi ra hoặc đi vào subnet đó.
- Trong Custom Route Table, bạn **không thể xóa root mặc định** nhưng có thể thêm các root mới.

**3. Internet Gateway (IGW)**

- **Internet Gateway là một thành phần của Amazon VPC được quản lý bởi AWS**.
- Có khả năng **mở rộng quy mô theo chiều ngang (scale out)** để đảm bảo các máy chủ trong VPC có thể **truy cập Internet**.
- Khi sử dụng Internet Gateway, bạn **không cần phải lo lắng về băng thông, lưu lượng, số lượng kết nối, cũng như việc cấu hình tự động mở rộng hay tính sẵn sàng**.
- IGW giúp **đơn giản hóa việc cấu hình mạng** so với môi trường truyền thống.
- Để một Public Subnet có thể truy cập Internet, cần có một **Internet Gateway được gắn vào VPC**, và bảng định tuyến của Public Subnet phải có một root dẫn tất cả lưu lượng ra ngoài (0.0.0.0/0) tới IGW đó. Các máy chủ trong Public Subnet cũng cần có địa chỉ IP public (ví dụ: Elastic IP Address).

**4. NAT Gateway (NGW)**

- **NAT Gateway là một tính năng của Amazon Virtual Private Cloud** cho phép các máy chủ ảo trong Private Subnet có thể **truy cập Internet hoặc các dịch vụ AWS khác**.
- Đặc điểm quan trọng của NAT Gateway là nó **chỉ chấp nhận kết nối chiều ra (outbound)** và **không chấp nhận kết nối chiều vào (inbound) trực tiếp từ Internet**. Điều này có nghĩa là các máy chủ bên trong Private Subnet có thể đi ra ngoài để tải bản vá hoặc gọi API, nhưng người dùng bên ngoài Internet không thể kết nối trực tiếp vào chúng.
- **NAT Gateway phải được đặt trong một Public Subnet**.
- Để các máy chủ trong Private Subnet truy cập Internet thông qua NAT Gateway, bảng định tuyến của Private Subnet phải được cấu hình để dẫn tất cả lưu lượng đi ra ngoài (0.0.0.0/0) tới NAT Gateway. Lưu lượng này sau đó sẽ đi qua NAT Gateway, rồi tới Internet Gateway và ra ngoài Internet.
- Mặc dù Private Subnet sử dụng NAT Gateway, nhưng **VPC vẫn cần có Internet Gateway** để NAT Gateway có thể định tuyến lưu lượng ra Internet.

# Firewall in VPC

### Understanding VPC Security Controls

**What are VPC Security Controls?**

- Provides multiple security features that function as virtual firewalls
- allowing you to precisely control network traffic at different layers of your infrastructure
- the two primary security mechanisms are Security Groups and Network Access Control Lists (NACLs).

### Security Groups

- A Security Group acts as a virtual firewall at the instance level,
- Controlling inbound and outbound traffic for your Amazon EC2 instances.
- Provide stateful filtering, meaning return traffic is automatically allowed regardless of outbound rules.

⚠️ **Important Considerations**

- Each EC2 instance can be associated with up to 5 Security Groups
- Security Groups operate at the instance level, not at the subnet level
- By default, all outbound traffic is allowed and all inbound traffic is denied
- Security Group rules can reference other Security Groups, AWS services, or IP ranges

🔒 **Security Note**

Security Groups are stateful, meaning if you send a request from your instance, the response traffic for that request is allowed to flow in regardless of inbound security group rules.

### Network Access Control Lists (NACLs)

**What is a Network ACL?**

A Network ACL functions as an optional security layer for your VPC that acts as a firewall controlling traffic in and out of one or more subnets. Unlike Security Groups, NACLs operate at the subnet level and provide stateless filtering.

**Pro Tip**

While Security Groups and NACLs can have similar rules, they work best together as complementary controls. Use Security Groups for fine-grained instance-level control and NACLs for broader subnet-level protection.

**Important Considerations**

- Each subnet must be associated with exactly one NACL (default or custom)
- NACLs are stateless, requiring explicit rules for both inbound and outbound traffic
- Rules are evaluated in numerical order, with lower numbers processed first
- The default NACL allows all inbound and outbound traffic

---

Trong kiến trúc VPC trên AWS, **Security Group (SG)** và **Network Access Control List (Network ACLs hay NACLs)** là hai tính năng tường lửa chính giúp kiểm soát lưu lượng mạng, đảm bảo an toàn cho các tài nguyên của bạn.

**1. Security Group (SG)**

- **Tường lửa ảo có trạng thái (Stateful)**: Tự động cho phép lưu lượng trả về nếu lưu lượng đi vào được cho phép.
- **Quy tắc "cho phép" (Allow Rules) duy nhất**: Chỉ có thể tạo quy tắc cho phép, không thể từ chối.
- **Áp dụng ở cấp độ ENI/Máy chủ ảo**: Kiểm soát riêng lẻ từng tài nguyên (ví dụ: máy chủ EC2).
- **Mặc định**: Chặn mọi truy cập đến (inbound) và cho phép mọi truy cập đi (outbound).
- **Nguồn**: Có thể dùng địa chỉ IP, cổng, giao thức hoặc **tên Security Group khác** để tự động cập nhật.

**2. Network ACLs (NACLs)**

- **Tường lửa ảo không trạng thái (Stateless)**: Yêu cầu cấu hình rõ ràng cho cả chiều đến và chiều đi.
- **Quy tắc "cho phép" (Allow) và "từ chối" (Deny)**: Xử lý quy tắc theo thứ tự số (từ trên xuống dưới), có quy tắc từ chối ẩn ở cuối (Rule 1000).
- **Áp dụng ở cấp độ Subnet**: Ảnh hưởng đến **tất cả các tài nguyên** trong subnet đó.
- **Mặc định**: Cho phép mọi truy cập đến và đi khi mới tạo.

Sự khác biệt cốt lõi giữa Security Group và Network ACL nằm ở **tính chất lưu giữ trạng thái (stateful/stateless)**, **loại quy tắc được hỗ trợ (chỉ allow/allow và deny)**, và **mức độ áp dụng (ENI vs. Subnet)**. Security Group thường được dùng để kiểm soát lưu lượng cho từng tài nguyên cụ thể, trong khi Network ACL cung cấp một lớp bảo mật rộng hơn ở cấp độ subnet.

- Create VPC
    
# Preparation Step

### Create VPC

### Create subnets

### Create internet gateway

### Create route table

### Create security group

### Enable VCP Flow Logs

VPC Flow Logs capture information about the IP traffic going to and from network interfaces in your VPC. This data is essential for security monitoring, network troubleshooting, and compliance auditing.

# Deploy Amazon EC2 Instances

### Create EC2 Server

### Test Connection

SSH (Secure Shell) **là một giao thức mạng dùng để thiết lập kết nối từ xa an toàn và mã hóa giữa hai máy tính**, cho phép người dùng truy cập và quản lý máy chủ hoặc thiết bị mạng một cách bảo mật qua mạng Internet không tin cậy. SSH sử dụng các kỹ thuật như xác thực người dùng và mã hóa dữ liệu để bảo vệ thông tin nhạy cảm khỏi bị đánh cắp hoặc thay đổi, thay thế các giao thức không an toàn như Telnet. 

### Create NAT Gateway

### Using Reachability Analyzer

### **AWS Systems Manager Session Manager**

AWS Systems Manager Session Manager provides secure, auditable, browser-based interactive shell access to EC2 instances without the need for SSH keys, bastion hosts, or open inbound ports in security groups.

### Benefits of Session Manager

🔒 **Enhanced Security**:

- No SSH keys to manage or rotate
- No open inbound ports required
- All sessions are logged and auditable
- IAM-based access control

💰 **Cost Optimization**:

- Eliminates need for bastion hosts
- Reduces NAT Gateway data transfer costs
- No additional infrastructure required

⚡ **Operational Excellence**:

- Centralized access management
- Session recording capabilities
- Integration with CloudTrail for compliance

### CloudWatch Monitoring and Alerting

# Setting up site to site VPN

**VPN Site-to-Site là kết nối được mã hóa, tạo ra một "đường hầm" an toàn giữa hai hoặc nhiều mạng riêng biệt (như các chi nhánh của một công ty) để chia sẻ tài nguyên và dữ liệu một cách bảo mật qua Internet, hoạt động như một mạng WAN duy nhất.** 

To connect an On-premise data center to Amazon VPC using a hard or soft VPN, depending on the specific requirements. To establish a Site-to-Site VPN connection, the following steps need to be taken:

## 1. Virtual Private Gateway (VPG) and Customer Gateway (CGW) Setup

- **Virtual Private Gateway (VPG)**: This serves as the control center that connects the virtual private network (VPN) within AWS.
- **Customer Gateway (CGW)**: This component represents the hard or soft VPN device located at the Client’s end.

## 2. VPN Tunnel Establishment

A VPN tunnel will be initiated as soon as data traffic is exchanged between AWS and the client’s network. It is important to specify the routing type to ensure secure and efficient data transmission:

- If the CGW on the client side supports Border Gateway Protocol (BGP), dynamic routing should be configured for the VPN connection.
- If not, static routing must be set up. For static routing, specific routes must be entered to establish the connection from the client’s side to the VPG at AWS. Additionally, the VPC routing must be configured to allow seamless data exchange within the VPN tunnel.

## 3. VPG, CGW, and VPN Features

Some key features of VPG, CGW, and VPN include:

- **VPG**: The terminal component of the VPN tunnel within AWS.
- **CGW**: Can be either a hardware device or a software application located at the Client’s end in the VPN tunnel.
- VPN tunnel connections are initiated from CGW to VPG.
- VPG supports both dynamic routing (BGP) and static routing.
- Each VPN connection comprises two tunnels for high availability.

## 4. Lab Setup and Configuration

The lab provides hands-on experience in setting up a Site-to-Site VPN connection in AWS. This solution is popular due to its cost-effectiveness and ease of configuration, as AWS offers instructions for various types of client devices. The primary responsibility of the customer is to prepare the internet connection, which will establish a secure tunnel (using IPSec) connecting to AWS via the VPN tunnel.

In the lab scope, there are two VPCs: the Main office (VPC **ASG**) and the Branch office (VPC **ASG VPN**), located in different Availability Zones (AZs) to ensure network diversity. While EC2 instances can be created in each VPC with external SSH access, they cannot communicate or ping each other using private IP addresses. The goal is to configure the VPN to enable private IP addresses to communicate over the Site-to-Site VPN.

### Create a VPN environment

### Create a VPN environment

- Create VPC for VPN

### **Create EC2 as a Customer Gateway**

### Configure VPN Connection

- Create virtual Private Gateway

- Create Customer Gateway

- Create VPN Connection

Không connect được với EC2 Customer Gateway. lỗi time out
### VPN Connection using Strongswan with Transit Gateway (Optional)