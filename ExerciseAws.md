# Một số khái niệm 
| Nhóm khái niệm            | Ý nghĩa chính                              | Dùng cho việc kết nối hay quản lý?          |
|--------------------------|-------------------------------------------|---------------------------------------------|
| Endpoint, URL, Hostname  | Địa chỉ để kết nối tới tài nguyên          | Kết nối                                    |
| ARN                      | Định danh duy nhất tài nguyên trong AWS    | Quản lý, phân quyền, gọi API               |
| Aurora Endpoints          | Các endpoint đặc thù của Aurora phục vụ kết nối theo vai trò | Kết nối (ghi, đọc, custom workload)      |
| Region, AZ               | Vị trí vật lý tài nguyên                   | Không kết nối trực tiếp, ảnh hưởng hiệu năng |

- AWS Endpoint và AWS PrivateLink
    - AWS Endpoint: 
        - Endpoint là điểm kết nối (một địa chỉ IP hoặc DNS) trong Virtual Private Cloud (VPC) để truy cập các dịch vụ AWS khác mà không phải đi qua internet công cộng.
        - Endpoint cho phép các tài nguyên trong VPC (như EC2, Lambda) kết nối trực tiếp đến dịch vụ AWS (ví dụ: S3, DynamoDB) bên trong mạng riêng của AWS, giúp tăng tính bảo mật và hiệu suất.
        - Endpoint là "cửa ngõ" bên trong VPC để truy cập dịch vụ AWS mà không cần IP public hay internet gateway.
        - Có 2 loại Endpoint phổ biến trong AWS:
            - Gateway Endpoint: thường dùng cho S3 và DynamoDB, hoạt động trên cơ chế định tuyến.
                - Mỗi Gateway Endpoint được tạo ra cho một dịch vụ AWS cụ thể như S3 hoặc DynamoDB.
                - Nếu bạn muốn kết nối tới nhiều dịch vụ khác nhau (ví dụ S3 và DynamoDB), bạn sẽ cần tạo một Gateway Endpoint cho mỗi dịch vụ.
            - Interface Endpoint: một Elastic Network Interface (ENI) có IP riêng trong subnet, kết nối đến dịch vụ thông qua PrivateLink.
        - **Cách sử dụng gateway endpoint:**
            - Một VPC có thể tạo nhiều Gateway Endpoint cùng lúc, với mỗi Gateway Endpoint phục vụ cho một dịch vụ đích cụ thể (service endpoint) như S3, DynamoDB,...
            - Nhiều dịch vụ hoặc tài nguyên bên trong cùng một VPC có thể sử dụng chung một Gateway Endpoint để giao tiếp với cùng một dịch vụ đích đó.
            - Gateway Endpoint sẽ được liên kết với các bảng định tuyến của VPC (hoặc subnet) để toàn bộ lưu lượng tới dịch vụ đó đều đi qua Gateway Endpoint này, thay vì ra Internet.
    - AWS PrivateLink:
        - AWS PrivateLink là công nghệ phía sau Interface Endpoint, giúp kết nối riêng tư, an toàn giữa VPC của bạn với dịch vụ AWS, dịch vụ bên thứ ba hoặc dịch vụ trong VPC khác mà không cần NAT, VPN, hoặc kết nối internet.
        - PrivateLink tạo một kênh bảo mật cho lưu lượng mạng, đảm bảo rằng toàn bộ traffic được giữ bên trong mạng AWS, không đi qua internet công cộng.
        - Nó sử dụng các Interface Endpoint (ENI) được gán IP private trong mạng VPC để làm "đầu mối" kết nối dịch vụ mà bạn muốn truy cập.
            - Interface Endpoint (ENI) trong AWS là một thành phần mạng logic (Elastic Network Interface) có địa chỉ IP nội bộ được tạo trong subnet của VPC, đóng vai trò như một điểm kết nối (điểm cuối) nội bộ để giao tiếp với các dịch vụ AWS hỗ trợ hoặc các dịch vụ private khác mà không cần lưu lượng mạng ra Internet.
                - Interface Endpoint sử dụng một Elastic Network Interface (ENI) có IP riêng trong subnet.
                - ENI này được gán làm điểm đầu vào cho các gói tin trong mạng VPC đến các dịch vụ hỗ trợ như CloudWatch, SNS, SQS, API Gateway, hoặc các dịch vụ PrivateLink.
        - Cho phép cung cấp dịch vụ từ VPC mình ra các VPC khách hàng khác qua PrivateLink, đồng thời kiểm soát quyền truy cập qua policy.
        - **Cách sử dụng PrivateLink:** 
            - Trong VPC của bạn (nguồn), bạn sẽ tạo một Interface Endpoint, đó chính là một ENI (Elastic Network Interface) đặt trong subnet của bạn.
            - Trong VPC của khách hàng hoặc dịch vụ (đích), bên cung cấp dịch vụ sẽ tạo một Endpoint Service (thường kết nối với Network Load Balancer hoặc dịch vụ cụ thể khác).
            - Giao tiếp diễn ra qua PrivateLink, kết nối riêng tư, không qua Internet.
            - PrivateLink sẽ kết nối ENI trong VPC của bạn với Endpoint Service trong VPC đích, giúp giao tiếp an toàn, bảo mật và hiệu suất cao giữa hai bên.
            ![alt text](image-1.png)
            
    - Tóm lại:
        - VPC Endpoint (Endpoint): điểm kết nối trong VPC của bạn để truy cập các dịch vụ AWS nội bộ (S3, DynamoDB, CloudWatch...). Chỉ hiệu quả trong phạm vi AWS dịch vụ hỗ trợ mà bạn sở hữu hoặc có quyền với tài nguyên đó.
            - Các dịch vụ nội bộ:
                - Amazon S3 (Simple Storage Service)
                - Amazon DynamoDB
                - Amazon RDS
                - AWS Systems Manager
                - Amazon SNS, SQS
        - AWS PrivateLink: mở rộng khái niệm Interface Endpoint để kết nối riêng tư an toàn đến dịch vụ ở VPC khác (có thể là dịch vụ AWS hoặc dịch vụ ứng dụng thuộc tài khoản khác), không cần thiết lập VPC peering hay mạng phức tạp.

## Resource nằm ngoài VPC
- Amazon S3 → buckets và objects không thuộc bất kỳ VPC nào. Muốn private access phải dùng VPC Endpoint (Gateway).

- Amazon DynamoDB → bản chất là service regional, không nằm trong VPC. Truy cập private cũng phải qua VPC Endpoint.

- Amazon SNS (Simple Notification Service) → topic/subscription không thuộc VPC.

- Amazon SQS (Simple Queue Service) → queue không thuộc VPC.

- AWS Lambda (default) → bản thân function không ở trong VPC, chỉ khi bạn cấu hình thì Lambda mới “attach” vào VPC (ENI trong subnet).

- API Gateway → endpoints mặc định nằm ngoài VPC, muốn private access thì tạo VPC Link hoặc Private API.

- AWS CloudFront → là edge service, chạy ở global edge locations, không thuộc VPC.

- AWS Route 53 → DNS service, không thuộc VPC (dù có thể liên kết với private hosted zone).

- AWS Kinesis (Data Streams, Firehose, Video Streams) → service regional, không nằm trong VPC.

- AWS Secrets Manager / Systems Manager Parameter Store → lưu trữ secrets/parameters, không nằm trong VPC.


## Phân biệt FSX, SMB, NFS, NAS

| Thuật ngữ  |  Loại |  Mục đích chính | Hệ điều hành đặc trưng | Ghi chú  |
|---|---|---|---|---|
| NFS  |  Giao thức chia sẻ file | Chia sẻ file, thư mục  |  Unix/Linux | Client-server, không hỗ trợ client-client  |
| SMB  |  Giao thức chia sẻ file | Chia sẻ file, thiết bị	  |  Windows (có thể dùng trên Linux với Samba) | Hỗ trợ client-client, chia sẻ đa dạng tài nguyên  |
| NAS  |  Thiết bị lưu trữ mạng |  Lưu trữ và chia sẻ file tập trung | Đa nền tảng  | Sử dụng NFS, SMB để truy cập  |
| FSx  |  Dịch vụ lưu trữ file trên AWS | Lưu trữ và quản lý file trên cloud  | Đa nền tảng tùy loại FSx  | Hỗ trợ SMB, NFS tùy loại dịch vụ  |

- **AWS FSX là gì?**
    - Là một dịch vụ lưu trữ file (file storage) được quản lý toàn phần trên nền tảng AWS, cung cấp các hệ thống file hiệu suất cao và khả năng mở rộng linh hoạt với các tính năng tương tự như hệ thống file truyền thống.
        - Có hai phiên bản chính của Amazon FSx phổ biến hiện nay:
            1. Amazon FSx for Windows File Server
                - Lưu trữ file chia sẻ tương thích với Windows, hỗ trợ giao thức SMB, NTFS và tích hợp với Microsoft [Active Directory](./ExerciseAws.md#active-directory-là-gì).
                - Phù hợp cho các khối lượng công việc Windows native, như home directories, ứng dụng doanh nghiệp, lưu trữ hồ sơ người dùng, truyền thông,...
                - Tối ưu cho độ trễ thấp, hiệu suất cao với lưu trữ trên ổ SSD.
            2. Amazon FSx for Lustre
                - Hệ thống file phân tán, hiệu suất cực cao, được thiết kế cho các khối lượng công việc tính toán khoa học, machine learning, xử lý video, HPC (High Performance Computing).
                - Tương thích tốt với lưu trữ object S3, cho phép đọc và ghi dữ liệu trực tiếp từ S3.

        ![alt text](image.png)

## Phân biệt client-server và client-client (P2P hay còn gọi là peer-to-peer)
1. Client-Server
    - Server: Máy chủ là trung tâm, lưu trữ dữ liệu, ứng dụng và cung cấp dịch vụ cho các client. Nó có thể là một máy tính mạnh, có khả năng xử lý nhiều yêu cầu cùng lúc. 
    - Client: Máy khách là các thiết bị của người dùng (máy tính, điện thoại,...) gửi yêu cầu đến server để truy cập tài nguyên hoặc dịch vụ. Client không lưu trữ dữ liệu hoặc chạy các ứng dụng quan trọng. 
    - Ưu điểm: Dễ quản lý, tập trung dữ liệu, bảo mật tốt hơn. Phù hợp cho các hệ thống lớn và phức tạp. 
    - Nhược điểm: Phụ thuộc vào máy chủ, nếu máy chủ gặp sự cố, toàn bộ hệ thống có thể bị ảnh hưởng. Chi phí đầu tư và bảo trì cao hơn. 
2. Client-Client (Peer-to-Peer):
    - Peer: Mỗi thiết bị trong mạng có thể là một peer, vừa là client vừa là server. Các peer giao tiếp trực tiếp với nhau để chia sẻ dữ liệu và tài nguyên.
    - Ưu điểm: Dễ triển khai, chi phí thấp, không phụ thuộc vào máy chủ trung tâm. Phù hợp cho các mạng nhỏ.
    - Nhược điểm: Khó quản lý, bảo mật kém hơn, hiệu suất có thể không ổn định. 

## AWS Storage Gateway là gì?
AWS Storage Gateway là một dịch vụ lưu trữ đám mây lai (hybrid cloud storage) của Amazon Web Services, cho phép doanh nghiệp kết nối hệ thống lưu trữ tại chỗ (on-premises) với lưu trữ đám mây AWS một cách bảo mật và hiệu quả. Dịch vụ này hỗ trợ việc tích hợp, sao lưu, mở rộng và truy cập dữ liệu giữa môi trường on-premises và đám mây AWS gần như không giới hạn, giúp đơn giản hóa quản lý lưu trữ và giảm chi phí vận hành.  

- Tức là từ góc nhìn của ứng dụng hoặc người dùng tại on-premises, AWS Storage Gateway như một phần mở rộng bộ nhớ hoặc ổ đĩa gắn mạng trong môi trường của họ, nhưng thực tế dữ liệu được lưu trữ và quản lý trên đám mây AWS.

- Bạn có thể coi AWS như một phần của hạ tầng lưu trữ mở rộng từ on-premises, cho phép tận dụng tính linh hoạt, mở rộng dung lượng và an toàn của đám mây trong khi vẫn giữ các ứng dụng và thao tác làm việc quen thuộc tại chỗ.

- Có 2 kiểu ứng dụng lưu trữ phổ biến:  
    - **File-based apps**: ứng dụng mong đợi dữ liệu ở dạng file system (thư mục, file .csv, .dcm, .txt…), và truy cập qua file protocol như NFS, SMB, CIFS.  
        - => cái này dùng **File Gateway**
    - **Block-based apps**: ví dụ database như Oracle, MySQL (cần raw block storage, iSCSI). 
        - => cái này dùng **Cached Volumes**

- AWS Storage Gateway có ba loại chính với các mục đích khác nhau:  
    - **File Gateway:** Cho phép truy cập dữ liệu và lưu trữ dưới dạng đối tượng trong Amazon S3 qua các giao thức tiêu chuẩn như NFS và SMB, phù hợp cho chia sẻ tệp và sao lưu. 
    ![alt text](image-7.png)    
    - **Volume Gateway:** Cung cấp lưu trữ dạng ổ đĩa ảo (iSCSI) để kết nối trực tiếp với Amazon S3, hỗ trợ mở rộng dung lượng lưu trữ on-premises.  
        - Stored Volumes: Dữ liệu chính được lưu trữ trên on-premises, còn backup snapshot được tự động sao lưu lên AWS (Amazon S3 qua EBS snapshot).  
        - Cached Volumes: Dữ liệu chính được lưu trữ trên AWS (Amazon S3) còn chỉ những dữ liệu truy cập thường xuyên mới được cache về on-premises để giảm độ trễ.  
    - **Tape Gateway:** Cung cấp giải pháp sao lưu với giao diện ảo iSCSI dành cho các hệ thống sao lưu băng từ truyền thống, lưu trên Amazon S3 Glacier hoặc Deep Archive.  

## AWS Global Accelerator là gì?
AWS Global Accelerator là một dịch vụ mạng của Amazon Web Services giúp cải thiện hiệu suất, độ sẵn sàng và tính an toàn bảo mật cho các ứng dụng của doanh nghiệp trên quy mô toàn cầu. Dịch vụ này cung cấp cho ứng dụng của bạn hai địa chỉ IP tĩnh (Anycast IP) hoạt động như điểm truy cập cố định, từ đó định tuyến lưu lượng mạng qua mạng nội bộ của AWS toàn cầu (AWS global network) để đến các điểm cuối (endpoint) gần người dùng nhất, giúp giảm độ trễ và tăng tốc độ truyền tải.

![alt text](image-10.png)

- Các điểm nổi bật của AWS Global Accelerator bao gồm:
    - Địa chỉ IP tĩnh toàn cầu: IP không thay đổi, giúp đơn giản hóa việc cấu hình tường lửa và các chính sách bảo mật.  
    - Định tuyến theo hiệu suất toàn cầu: Tự động định tuyến lưu lượng đến điểm cuối tốt nhất dựa trên hiệu suất và trạng thái sức khỏe của điểm cuối.  
    - Chấm dứt TCP tại biên mạng: Giúp tối ưu hiệu suất truyền TCP/UDP từ người dùng đến AWS.  
        - TCP (Giao thức điều khiển truyền dẫn):  
            - Là giao thức hướng kết nối, nghĩa là trước khi gửi dữ liệu, hai máy (gửi và nhận) sẽ thiết lập một kết nối ổn định giống như "bắt tay" với nhau.  
            - TCP đảm bảo dữ liệu được gửi đi đúng thứ tự, không bị mất mát và được kiểm tra lỗi, nếu bị mất hay lỗi sẽ được gửi lại.  
            - Vì vậy, TCP đảm bảo độ tin cậy cao, nhưng truyền dữ liệu chậm hơn và tốn tài nguyên hơn.  
            - Thường dùng trong các ứng dụng cần độ chính xác như gửi file, tải trang web, email.  
        - UDP (Giao thức gói dữ liệu người dùng):  
            - Là giao thức không hướng kết nối, không cần thiết lập trước kết nối, chỉ đơn giản gửi dữ liệu đi mà không chờ xác nhận.  
            - UDP không đảm bảo dữ liệu đến đích đúng thứ tự, không kiểm tra lỗi hay gửi lại dữ liệu bị mất.  
            - Do đó, UDP có tốc độ truyền nhanh hơn, độ trễ thấp hơn nhưng ít tin cậy hơn.  
            - Phù hợp cho các ứng dụng cần tốc độ cao như gọi điện video, streaming, game trực tuyến.  
    - Khả năng xử lý lỗi và chuyển đổi dự phòng nhanh khi một điểm cuối gặp sự cố.  
    - Kiểm soát chi tiết luồng lưu lượng cho phép điều chỉnh phân phối lưu lượng theo khu vực.  
    - Kháng tấn công DDoS tại biên khi tích hợp với AWS Shield.  
    - Hỗ trợ mang theo địa chỉ IP riêng của doanh nghiệp (Bring Your Own IP - BYOIP).
    - Global Accelerator không trực tiếp hỗ trợ S3 buckets (chỉ ALB, NLB, EC2 IP).  
        - Dịch vụ được AWS Global Accelerator hỗ trợ:
            - Bộ cân bằng tải (Load Balancers) của AWS: bao gồm Network Load Balancer (NLB) và Application Load Balancer (ALB).
            - Các phiên bản EC2 (Elastic Compute Cloud) có địa chỉ IP Elastic IP (EIP).
            - Các địa chỉ IP tĩnh bên trong Virtual Private Cloud (VPC) có thể dùng làm điểm cuối.
            - Các endpoint (điểm cuối) của các dịch vụ AWS mà ứng dụng bạn triển khai liên tục nhận lưu lượng mạng.
        - Dịch vụ không được Global Accelerator hỗ trợ:
            - Các dịch vụ không có endpoint IP tĩnh hoặc không hỗ trợ kết nối trực tiếp qua IP, ví dụ một số dịch vụ serverless hoặc dịch vụ chỉ làm việc qua DNS.
            - AWS CloudFront (dịch vụ CDN) không dùng Global Accelerator mà có hệ thống và cơ chế riêng để phân phối nội dung nội vùng và toàn cầu.
            - Các dịch vụ quản lý lưu trữ như S3 không trực tiếp tích hợp với Global Accelerator vì thường truy cập qua DNS.
            - Một số dịch vụ AWS dùng giao thức khác ngoài TCP/UDP có thể không phù hợp hoặc không được hỗ trợ tối ưu.

## Phân biệt Instance Store, EBS, EFS
[Click zô đây mà xem](https://viblo.asia/p/phan-biet-instance-store-ebs-efs-W13VMe1xVY7)
![alt text](image-3.png)

**Instance Store**
- Là local block storage trực tiếp gắn vào physical host (NVMe SSD).
- Ultra-low latency (microseconds), cực cao throughput (millions TPS).
- Nhược: ephemeral → data mất khi instance terminate.
![alt text](image-4.png)

## S3 Intelligent-Tiering là gì?
S3 Intelligent-Tiering là một tính năng của Amazon S3, dịch vụ lưu trữ đám mây của AWS, được thiết kế để tự động tối ưu hóa chi phí lưu trữ bằng cách di chuyển dữ liệu giữa các lớp lưu trữ khác nhau dựa trên tần suất truy cập. Nó theo dõi việc truy cập dữ liệu và tự động chuyển các đối tượng không thường xuyên truy cập sang các lớp lưu trữ có chi phí thấp hơn, giúp bạn tiết kiệm tiền mà không cần thay đổi ứng dụng. 

- Tự động hóa: S3 Intelligent-Tiering tự động theo dõi mức độ truy cập dữ liệu và di chuyển các đối tượng giữa các lớp lưu trữ (như S3 Standard, S3 Standard-IA, S3 Glacier Instant Retrieval, S3 Glacier Flexible Retrieval, S3 Glacier Deep Archive) dựa trên tần suất truy cập.  
- Tối ưu hóa chi phí: Bằng cách tự động chuyển dữ liệu, S3 Intelligent-Tiering giúp bạn tiết kiệm chi phí lưu trữ mà không cần phải quản lý thủ công các lớp lưu trữ khác nhau.  
- Ba lớp lưu trữ: S3 Intelligent-Tiering hỗ trợ ba lớp truy cập hiệu suất cao: truy cập thường xuyên (frequent access), truy cập ít thường xuyên (infrequent access), và lưu trữ (archive).  

## Gateway Load Balancer (GWLB) là gì
Gateway Load Balancer (GWLB) là một dịch vụ cân bằng tải của AWS hoạt động ở lớp mạng (Layer 3) trong mô hình OSI, giúp dễ dàng triển khai, mở rộng và quản lý các thiết bị mạng ảo của bên thứ ba như tường lửa, hệ thống phát hiện và ngăn chặn xâm nhập (IDS/IPS), hệ thống kiểm tra gói tin sâu (deep packet inspection),...

**Feature**  
- Hoạt động ở tầng 3 (Layer 3 – mạng) xử lý các gói IP, cung cấp điểm vào và ra duy nhất cho lưu lượng mạng cần đi qua các thiết bị ảo.
- Cân bằng tải giữa nhiều thiết bị mạng ảo, giúp tối ưu tài nguyên và tăng tính sẵn sàng.
- Cổng mạng trong suốt (transparent network gateway) không thay đổi nội dung gói tin, cho phép giao tiếp và kiểm tra lưu lượng mạng liền mạch.
- Sử dụng giao thức GENEVE (Generic Network Virtualization Encapsulation) trên cổng 6081 để truyền các gói mạng trong môi trường ảo hóa.
- Hỗ trợ triển khai thiết bị mạng ảo của các nhà cung cấp thứ ba trong môi trường AWS.
- Giúp mở rộng quy mô và tự động cân bằng tải lưu lượng qua các thiết bị mạng ảo.

**Usecase**  
- Triển khai các thiết bị bảo mật mạng ảo như tường lửa, IDS/IPS, hệ thống phát hiện phần mềm độc hại.
- Dùng GWLB khi cần kiểm tra, lọc, hoặc xử lý lưu lượng mạng với các thiết bị ảo chuyên dụng.
- Quản lý lưu lượng mạng phức tạp, cân bằng tải yêu cầu cao về độ trễ và băng thông.
- Kết nối các mạng riêng ảo (VPC) với thiết bị mạng ảo để đảm bảo an toàn và tuân thủ chính sách bảo mật.


## ElastiCache là gì?
Amazon ElastiCache là một dịch vụ bộ nhớ đệm (cache) được quản lý toàn phần trên nền tảng đám mây AWS, giúp tăng hiệu năng và giảm độ trễ của ứng dụng bằng cách lưu trữ dữ liệu trong bộ nhớ (in-memory) thay vì truy cập chậm qua ổ đĩa hoặc cơ sở dữ liệu truyền thống. ElastiCache hỗ trợ hai engine phổ biến là Redis và Memcached, tuân thủ các giao thức tương ứng, cho phép tương thích và sử dụng dễ dàng với các ứng dụng hiện có.

**Các game hoặc hệ thống realtime thường ghi trực tiếp dữ liệu user activity vào Redis ([in-memory](./ExerciseAws.md#in-memory-database-là-gì)), sau đó mới sync ra RDS hoặc S3 để phân tích lâu dài.**  

- Cải thiện thời gian phản hồi và tải dữ liệu nhanh hơn nhiều với độ trễ chỉ tính bằng micro giây hoặc mili giây.  

- Giảm tải lên cơ sở dữ liệu chính, giúp ứng dụng xử lý với hiệu năng cao hơn.  

- Quản lý và vận hành bộ nhớ đệm tự động, bao gồm vá lỗi, giám sát, sao lưu và phục hồi.  

- Hỗ trợ mở rộng quy mô linh hoạt từ vài nút đến hàng trăm triệu thao tác mỗi giây.  

- Cung cấp các tính năng bảo mật (VPC, IAM) và tuân thủ các tiêu chuẩn như HIPAA, PCI DSS. 

- Ví dụ sử dụng Amazon ElastiCache:
    - Lưu bộ nhớ đệm cho ứng dụng web: Khi một trang web cần truy vấn dữ liệu người dùng hoặc kết quả tính toán phức tạp, thay vì truy vấn trực tiếp vào cơ sở dữ liệu, dữ liệu này sẽ được lưu trữ trong ElastiCache. Sự truy xuất dữ liệu từ ElastiCache rất nhanh, giúp giảm độ trễ và tăng tốc độ phản hồi trang web.
    - Quản lý phiên (session store): ElastiCache thường được dùng làm kho lưu trữ phiên cho các ứng dụng web, đặc biệt là các ứng dụng phân tán hoặc microservices cần chia sẻ trạng thái phiên giữa các thành phần khác nhau.
    - Hàng đợi tác vụ (queue): Sử dụng cấu trúc dữ liệu như danh sách trong Redis (thuộc ElastiCache) để xây dựng hàng đợi tác vụ xử lý theo thứ tự hoặc các tính năng truyền tin đảm bảo.
    - Bảng xếp hạng (leaderboard) trong game: Lưu trạng thái và điểm số người chơi trong bộ nhớ để truy cập nhanh và cập nhật liên tục.
    - Tăng tốc dữ liệu cho các ứng dụng machine learning: Lưu trữ các mô hình hoặc thông tin tạm thời giúp tối ưu thời gian đào tạo và suy luận.
    - Phân tích theo thời gian thực: Kết hợp với các dịch vụ phát trực tuyến dữ liệu (như Kinesis), ElastiCache cung cấp nơi lưu trữ dữ liệu trung gian với độ trễ thấp để phân tích nhanh.

Amazon ElastiCache thường được dùng để lưu trữ dữ liệu tạm thời như session người dùng, kết quả truy vấn cơ sở dữ liệu, hoặc các dữ liệu tính toán phức tạp nhằm tăng tốc ứng dụng web, phân tích, AI, và nhiều trường hợp cần xử lý nhanh.

**khác nhau giữa `Amazon ElastiCache for Redis` và `Amazon ElastiCache for Memcached`**  
| Tiêu chí                      | Amazon ElastiCache for Redis                                               | Amazon ElastiCache for Memcached                                            |
|------------------------------|---------------------------------------------------------------------------|-----------------------------------------------------------------------------|
| **Tính năng**                  | Hỗ trợ cấu trúc dữ liệu nâng cao (danh sách, tập hợp, map, sorted set,…) - giao dịch, pub/sub, scripting Lua, sao chép dữ liệu, snapshots, persistence. | Đơn giản, chỉ hỗ trợ key-value cache thuần túy, không hỗ trợ các cấu trúc nâng cao. |
| **Kiến trúc**                  | Đơn luồng (single-threaded) nhưng mạnh về tính năng; hỗ trợ clustering và replication. | Đa luồng (multi-threaded), tối ưu cho hiệu năng cao với workload thuần cache. |
| **Persistent (lưu trữ dữ liệu lâu dài)** | Có hỗ trợ lưu snapshot và ghi log để phục hồi dữ liệu.                     | Không hỗ trợ persistent, dữ liệu chỉ tồn tại trong bộ nhớ, mất khi restart. |
| **Replication (sao chép dữ liệu)** | Hỗ trợ replication với failover tự động giúp tăng độ tin cậy.              | Không hỗ trợ replication.                                                    |
| **Phân vùng dữ liệu (scaling)**   | Hỗ trợ phân vùng dữ liệu qua clustering (sharding).                        | Hỗ trợ phân vùng dữ liệu qua client-side partitioning.                      |
| **Hỗ trợ giao dịch, pub/sub**   | Có hỗ trợ các tính năng giao dịch, pub/sub, scripting Lua.                 | Không có.                                                                   |
| **Độ phức tạp và tùy biến**     | Phức tạp hơn, nhiều tính năng nâng cao, cần quản lý các cấu hình đa dạng hơn.| Đơn giản hơn, dễ triển khai cho các trường hợp cache đơn giản.              |
| **Hiệu suất**                  | Độ trễ sub-millisecond, hiệu suất cao nhưng có thể thấp hơn Memcached cho workload thuần cache.| Độ trễ sub-millisecond, tối ưu hiệu suất thuần cache, xử lý đa luồng.      |
| **Trường hợp sử dụng**          | Ứng dụng cần cache phức tạp, phân tích theo cấu trúc dữ liệu, cần độ bền và sao chép, pub/sub.| Cache đơn giản, tăng tốc ứng dụng với key-value, flood cache, không cần lưu lại trạng thái. |

Amazon ElastiCache is an in-memory database. With ElastiCache Memcached there is no data replication or high availability. As you can see in the diagram, each node is a separate partition of data:
![alt text](image-5.png)


Therefore, the Redis engine must be used which does support both data replication and clustering. The following diagram shows a Redis architecture with cluster mode enabled:
![alt text](image-6.png)


## In-memory database là gì?
In-memory database (Cơ sở dữ liệu trong bộ nhớ) là loại cơ sở dữ liệu lưu trữ và xử lý dữ liệu trực tiếp trong bộ nhớ chính (RAM) thay vì lưu trữ trên ổ cứng hoặc SSD như cơ sở dữ liệu truyền thống. Điều này giúp tăng tốc độ truy cập và xử lý dữ liệu lên rất nhiều lần vì truy cập RAM nhanh hơn truy cập ổ đĩa.

Cơ sở dữ liệu in-memory thường được thiết kế để hỗ trợ các ứng dụng cần tốc độ xử lý cực nhanh, yêu cầu thời gian phản hồi tính bằng micro giây hoặc có lưu lượng truy cập đột biến lớn như hệ thống bảng xếp hạng trò chơi, cửa hàng theo phiên, phân tích dữ liệu theo thời gian thực.

Đặc điểm chính của in-memory database:
- Dữ liệu được lưu trữ toàn bộ hoặc một phần lớn trong RAM (bộ nhớ truy cập ngẫu nhiên).
- Truy xuất dữ liệu nhanh, giảm độ trễ so với hệ thống lưu trữ thường.
- Một số hệ thống hỗ trợ tính “luôn duy trì” (durability) bằng cách ghi log hoặc snapshot để tránh mất dữ liệu khi mất điện.
- Phù hợp với tình huống cần dữ liệu realtime, phân tích và xử lý nhanh.


## Các loại port phổ biến dễ nhớ

**Nhóm A — Public-facing**  
- 80 và 443: Web cho cả thế giới.  
    - 80 = HTTP (không bảo mật)  
    - 443 = HTTPS (bảo mật, chuẩn hiện tại)  
- Chỉ mở inbound từ 0.0.0.0/0 cho public web tier.  

**Nhóm B — Internal service**  
- Database:
    - 1433 = Microsoft SQL Server (bạn nhớ “MS” = Microsoft SQL)
    - 3306 = MySQL (số 33 giống chữ “MM” = MySQL)
    - 5432 = PostgreSQL (bạn nhớ 5-4-3-2 như countdown)
- Chỉ mở inbound từ SG của tier bên trên (ví dụ: Web tier SG).

**Nhóm C — Admin/Dev**  
- 22 = SSH (dễ nhớ vì hình số 2 giống chữ “S” = SSH)  
- 3389 = RDP (Windows)  
- Chỉ mở inbound từ IP admin cụ thể, không public.  

## Amazon EKS là gì?
Amazon EKS là dịch vụ Kubernetes được quản lý toàn phần của AWS, giúp dễ dàng triển khai, quản lý và mở rộng các cụm Kubernetes trên hạ tầng AWS và cả tại chỗ.

**Feature**  
- Quản lý tầng control plane với các thành phần như kube-apiserver, etcd, kube-scheduler, kube-controller-manager tự động, đảm bảo HA.
- Tích hợp các tiện ích bổ sung như CoreDNS, kube-proxy, AWS VPC CNI cho mạng Kubernetes và các trình điều khiển lưu trữ (Amazon EBS, EFS).
- Hỗ trợ mở rộng quy mô, tự động bật tắt node (Cluster Autoscaler).
- Bảo mật tích hợp với AWS IAM để quản lý truy cập theo vai trò (RBAC).
- Hỗ trợ triển khai ứng dụng trên nhiều môi trường: đám mây AWS, on-premises, biên mạng (EKS Anywhere, AWS Outposts).
- Có khả năng quan sát, giám sát, và tích hợp với các dịch vụ AWS khác.

**Use case**  
- Chạy các ứng dụng microservices quy mô lớn.
- Triển khai CICD tự động với container hóa.
- Xử lý dữ liệu, AI/ML trên nền tảng container.
- Mở rộng ứng dụng nhanh chóng khi cần thêm tài nguyên.

## VPC CNI plugin là gì?
- VPC CNI plugin là viết tắt của Virtual Private Cloud Container Network Interface plugin do AWS phát triển, dùng trong môi trường Kubernetes (như Amazon EKS) để quản lý mạng cho các Pod trong cluster.  
- Cụ thể, VPC CNI plugin có các đặc điểm chính sau:  
    - Cho phép mỗi Pod trong Kubernetes được gán địa chỉ IP trực tiếp từ dải mạng VPC giống như các instance EC2 bình thường, giúp Pod có thể giao tiếp trực tiếp trong mạng VPC mà không cần overlay mạng phức tạp.  
    - Quản lý các Elastic Network Interfaces (ENI) và địa chỉ IP trên từng node EC2, tự động cấp phát IP cho Pod và đính kèm các ENI phụ (secondary ENI) khi cần để mở rộng số lượng Pod có thể chạy trên một node.  
    - Các Pods chia sẻ namespace mạng, có thể giao tiếp nội bộ với nhau qua IP riêng của pod.  
    - Hỗ trợ quản lý "warm pool" IP để cấp phát nhanh địa chỉ IP cho Pod khi tạo mới, giảm độ trễ khởi tạo.
    - Giới hạn số lượng Pod trên mỗi node phụ thuộc vào giới hạn ENI và IP trên instance type tương ứng.  
- Tóm lại, VPC CNI plugin giúp tích hợp mạng của Kubernetes với mạng VPC AWS thực sự, mang lại hiệu suất mạng tốt và bảo mật cao, đồng thời đơn giản hóa quản lý IP cho pods trong môi trường EKS hoặc Kubernetes chạy trên AWS.  

## Amazon Kinesis là gì?
Amazon Kinesis là một dịch vụ của Amazon Web Services (AWS) giúp thu thập, xử lý và phân tích luồng dữ liệu (stream data) theo thời gian thực (realtime). Kinesis cho phép xử lý lượng lớn dữ liệu phát sinh liên tục từ nhiều nguồn khác nhau như nhật ký ứng dụng (logs), dữ liệu click từ website (clickstream), giao dịch tài chính, mạng xã hội, video streaming, v.v.

**Feature**
- Khả năng thu nhận và xử lý hàng terabytes dữ liệu mỗi giờ.
- Hỗ trợ nhiều nguồn dữ liệu (producers) cùng lúc gửi dữ liệu tới hệ thống.
- Cung cấp nhiều thành phần (components):
    - Kinesis Data Streams: Thu thập và lưu trữ dữ liệu streaming để phân tích hoặc xử lý.
    - Kinesis Data Firehose: Dịch vụ tải dữ liệu streaming tự động tới các kho dữ liệu (như Amazon S3, Redshift...).
    - Kinesis Data Analytics: Phân tích dữ liệu streaming theo thời gian thực bằng SQL.
    - Kinesis Video Streams: Thu thập, xử lý và lưu trữ dữ liệu video streaming.

## Kinesis Data Firehose và Kinesis Data Streams

| Tiêu chí           | Kinesis Data Streams                             | Kinesis Data Firehose                  |
|--------------------|-------------------------------------------------|-------------------------------------|
| Loại dịch vụ       | Dịch vụ streaming có lưu trữ dữ liệu, Hỗ trợ ordering trên mỗi shard: các record put vào cùng shard sẽ được giữ thứ tự.            | Dịch vụ streaming không lưu trữ, truyền tiếp dữ liệu |
| Quản lý hạ tầng    | Người dùng quản lý shard, scale, consumer       | Serverless, tự động scale, không cần quản lý shard |
| Lưu trữ dữ liệu    | Có lưu trữ từ 24h đến 7 ngày, hỗ trợ đọc lại    | Không lưu trữ, dữ liệu đẩy nhanh đến điểm đến |
| Xử lý dữ liệu      | Người dùng viết ứng dụng xử lý, phân tích        | Thường dùng Lambda để chuyển đổi hoặc enrich dữ liệu |
| Độ trễ             | Thời gian thực (real-time)                        | Gần thời gian thực (near real-time), độ trễ vài giây |
| Điểm đến dữ liệu   | Nhiều consumer, có thể tùy chỉnh                 | Tự động đẩy đến S3, Redshift, OpenSearch, HTTP endpoints |
| Mục đích sử dụng   | Xử lý, phân tích dữ liệu streaming phức tạp      | Thu thập và tải dữ liệu streaming đơn giản vào kho dữ liệu |

## AWS Direct Connect có 2 loại là DX và VIF
1. DX (Direct Connect) Connection
    - Là kết nối vật lý chuyên dụng (physical dedicated connection) hoặc kết nối do đối tác cung cấp (hosted connection) giữa mạng doanh nghiệp với điểm AWS Direct Connect Location.  
    - Đây là đường truyền mạng vật lý (như cáp quang Ethernet) có băng thông từ 1 Gbps đến 100 Gbps tùy thuộc lựa chọn.
    - Có thể coi DX Connection là "đường ống" mạng vật lý kết nối hạ tầng bạn với AWS, nhưng chưa phân chia trực tiếp cho các mục đích sử dụng cụ thể.  
2. VIF (Virtual Interface - Giao diện ảo)
    - Là các kết nối logic tách riêng biệt (virtual LAN - VLAN) được tạo trên một DX Connection vật lý.  
        - VLAN (Virtual Local Area Network) hay còn gọi là mạng LAN ảo, là một kỹ thuật trong mạng máy tính để tạo ra các mạng LAN độc lập về mặt logic trên cùng một hạ tầng vật lý chung. Thay vì phải có nhiều mạng LAN riêng biệt vật lý với thiết bị riêng, VLAN cho phép chia nhỏ một mạng LAN vật lý thành nhiều phân đoạn mạng logic tách biệt.
    - Một DX Connection vật lý có thể chia thành nhiều VIF để phục vụ nhiều mục đích và dịch vụ khác nhau cùng lúc, tách biệt với nhau thông qua VLAN.  
    - Có 3 loại VIF chính:  
        - Private VIF: Kết nối vào VPC của bạn, sử dụng IP riêng (private IP).  
        - Public VIF: Kết nối để truy cập các dịch vụ AWS công cộng (như S3, EC2 public endpoints) qua IP công cộng nhưng đi qua kết nối riêng thay vì Internet.  
        - Transit VIF: Dùng cho kết nối đến AWS Transit Gateway để định tuyến giữa nhiều VPC hoặc kết nối phức tạp hơn.  

## AWS Network Firewall là gì
- AWS Network Firewall là một dịch vụ tường lửa mạng được quản lý hoàn toàn bởi AWS, thiết kế đặc biệt để bảo vệ các Amazon Virtual Private Cloud (VPC). Dịch vụ này cung cấp khả năng phát hiện xâm nhập và ngăn chặn các mối đe dọa mạng bằng cách áp dụng các bộ quy tắc tường lửa chi tiết trên lưu lượng mạng đi vào và đi ra khỏi các VPC.  
- Các điểm chính về AWS Network Firewall:  
    - Dịch vụ quản lý tường lửa mạng lưu giữ trạng thái (stateful firewall) giúp giám sát và kiểm soát lưu lượng mạng theo trạng thái kết nối, thay vì chỉ dựa vào các quy tắc đơn giản.  
    - Cho phép thiết lập các chính sách tường lửa linh hoạt và chi tiết, với khả năng kiểm soát sâu về lưu lượng truy cập, chặn các hành vi nghi ngờ hoặc không mong muốn như chặn các giao thức không an toàn hoặc các địa chỉ IP nguy hiểm.  
    - Hỗ trợ tích hợp các bộ quy tắc mã nguồn mở phổ biến như Suricata để xử lý các quy tắc phức tạp.  
    - Có khả năng tự động điều chỉnh quy mô theo lưu lượng mạng nên không cần người dùng phải lo về phần cứng hay cấu hình mở rộng.  
    - Tích hợp dễ dàng với các công cụ quản lý tường lửa tập trung của AWS, cho phép xây dựng và áp dụng các chính sách tường lửa một cách đồng bộ trên nhiều tài khoản và VPC.  
    - Thường được triển khai theo mô hình phân tán hoặc tập trung tùy theo nhu cầu bảo mật và kiến trúc mạng.  
- Tóm lại, AWS Network Firewall là dịch vụ tường lửa mạng tiên tiến trên AWS, giúp bảo vệ mạng VPC bằng cách kiểm soát chi tiết lưu lượng, phát hiện và ngăn chặn xâm nhập một cách tự động và dễ dàng mở rộng.

## Amazon Aurora là gì?
Là một dịch vụ cơ sở dữ liệu quan hệ (Relational Database Service) được phát triển và cung cấp hoàn toàn bởi Amazon Web Services (AWS), tối ưu hóa cho môi trường đám mây. Aurora tương thích với hai hệ quản trị cơ sở dữ liệu mã nguồn mở phổ biến là MySQL và PostgreSQL.

- Điểm nổi bật của Amazon Aurora:
    - Hiệu năng cao: Aurora nhanh gấp 5 lần MySQL tiêu chuẩn và gấp 3 lần PostgreSQL thông thường khi chạy trên cùng phần cứng, giúp xử lý dữ liệu nhanh và hiệu quả hơn.
    - Khả năng mở rộng tự động: Có thể tự động mở rộng dung lượng lưu trữ từ 10GB đến 128TB mà không làm gián đoạn hoạt động của cơ sở dữ liệu.
    - Độ sẵn sàng cao và độ bền dữ liệu: Aurora sao lưu dữ liệu liên tục đến Amazon S3 và sao chép dữ liệu qua ít nhất 3 vùng sẵn sàng (AZ) với 15 bản sao chỉ đọc giúp tăng khả năng phục hồi và chịu lỗi.
    - Quản lý hoàn toàn: Aurora được quản lý tự động bởi dịch vụ Amazon RDS, giúp người dùng không phải quản lý phần cứng, vá lỗi hay sao lưu thủ công, tiết kiệm thời gian và chi phí vận hành.
    - Tính tương thích cao: Aurora tương thích với MySQL và PostgreSQL nên các ứng dụng dùng 2 DBMS này có thể chuyển sang Aurora mà không cần thay đổi nhiều mã nguồn hoặc công cụ kết nối.
    - Bảo mật: Aurora hỗ trợ mã hóa dữ liệu lúc nghỉ và truyền, đồng thời tích hợp các tính năng bảo mật nâng cao của AWS.
    - Sao lưu tự động liên tục và phục hồi điểm thời gian (PITR).

- Custom endpoint trong Aurora như thế nào?
    - Là một loại endpoint tùy chỉnh, cho phép bạn xác định một nhóm các DB instance (phiên bản cơ sở dữ liệu) cụ thể trong một cụm Aurora để kết nối. Thay vì kết nối đến một endpoint mặc định (như Writer Endpoint hay Reader Endpoint), custom endpoint cho phép bạn kết nối đến một tập con các instance mà bạn chọn, từ đó cân bằng tải và phân phối kết nối theo cách bạn muốn.
        - Bạn có thể chọn một nhóm các DB instance phù hợp với đặc điểm hoặc mục đích sử dụng riêng, ví dụ như instance có hiệu năng cao dành cho các tác vụ phức tạp, hoặc instance thấp hơn cho các truy vấn báo cáo nhẹ.
        - Khi kết nối đến custom endpoint, Aurora sẽ tự động cân bằng kết nối giữa các instance trong nhóm đó, giúp phân phối tải tốt hơn mà không cần phải tự mình quản lý từng kết nối đến instance.
        - Custom endpoint giúp bạn đơn giản hóa quản lý kết nối khi có nhiều instance với cấu hình khác nhau trong cùng một cụm mà không phải dùng thủ công DNS hay CNAME để phân tán kết nối.
        - Mỗi cụm Aurora chỉ có thể tạo tối đa 5 custom endpoints.
        - Không sử dụng custom endpoint cho Aurora Serverless v1 (chỉ hỗ trợ provisioned và Aurora Serverless v2).
    - Ví dụ sử dụng: 
        - Bạn có thể tạo một custom endpoint kết nối đến nhóm instance có bộ nhớ lớn, CPU mạnh cho các ứng dụng cần tốc độ xử lý cao.
        - Một endpoint khác có thể kết nối đến các instance khác để xử lý các truy vấn báo cáo nhẹ hoặc các tác vụ phụ trợ không cần hiệu năng cao.
        - Giúp phân chia nhóm người dùng hoặc ứng dụng kết nối tới các nhóm instance tương ứng mà vẫn đảm bảo cân bằng tải động.

            ```javascript
            const mysql = require('mysql');

            // Kết nối tới Writer Endpoint (ghi dữ liệu)
            const writerConnection = mysql.createConnection({
            host: 'your-cluster-writer-endpoint.cluster-xxxxxxxx.us-east-1.rds.amazonaws.com',
            user: 'your_user',
            password: 'your_password',
            database: 'your_database'
            });

            // Kết nối tới Reader Endpoint (chỉ đọc dữ liệu)
            const readerConnection = mysql.createConnection({
            host: 'your-cluster-reader-endpoint.cluster-ro-xxxxxxxx.us-east-1.rds.amazonaws.com',
            user: 'your_user',
            password: 'your_password',
            database: 'your_database'
            });

            // Kết nối tới Custom Endpoint (ví dụ nhóm instance chuyên cho workload báo cáo)
            const customConnection = mysql.createConnection({
            host: 'your-cluster-custom-endpoint.cluster-cust-xxxxxxxx.us-east-1.rds.amazonaws.com',
            user: 'your_user',
            password: 'your_password',
            database: 'your_database'
            });

            // Hàm thực hiện truy vấn ghi trên Writer Endpoint
            function writeData(query, params) {
            writerConnection.query(query, params, (error, results) => {
                if (error) throw error;
                console.log('Write success:', results);
            });
            }

            // Hàm thực hiện truy vấn đọc trên Reader Endpoint
            function readData(query, params) {
            readerConnection.query(query, params, (error, results) => {
                if (error) throw error;
                console.log('Read results:', results);
            });
            }

            // Hàm thực hiện truy vấn báo cáo trên Custom Endpoint
            function reportQuery(query, params) {
            customConnection.query(query, params, (error, results) => {
                if (error) throw error;
                console.log('Report results:', results);
            });
            }
            ```

## AWS RDS là gì?
AWS RDS (Amazon Relational Database Service) là một dịch vụ cơ sở dữ liệu quan hệ được quản lý hoàn toàn bởi Amazon Web Services. Dịch vụ này giúp đơn giản hóa việc thiết lập, vận hành và mở rộng các cơ sở dữ liệu quan hệ trên môi trường đám mây AWS.
- Tự động hóa các tác vụ quản trị như cấu hình phần cứng, cài đặt bản vá, sao lưu dữ liệu, và phục hồi điểm thời gian.
- Hỗ trợ nhiều hệ quản trị cơ sở dữ liệu phổ biến như MySQL, PostgreSQL, Oracle, Microsoft SQL Server, MariaDB, và Amazon Aurora.
- Khả năng mở rộng linh hoạt về tài nguyên tính toán và dung lượng lưu trữ theo yêu cầu ứng dụng.
- Tính năng độ sẵn sàng cao với triển khai đa vùng (Multi-AZ) và khả năng sao chép chỉ đọc qua Read Replicas.
- Kiểm soát bảo mật chặt chẽ qua tích hợp với AWS Identity and Access Management (IAM), Virtual Private Cloud (VPC), và mã hóa dữ liệu.
- Giúp giảm bớt gánh nặng vận hành cơ sở dữ liệu, cho phép đội ngũ phát triển tập trung vào xây dựng ứng dụng thay vì quản lý hạ tầng cơ sở dữ liệu.

## RDS Proxy là gì?
AWS RDS Proxy là một dịch vụ proxy cơ sở dữ liệu được quản lý toàn phần dành cho Amazon RDS và Amazon Aurora. Nó nằm giữa ứng dụng và cơ sở dữ liệu để tổng hợp và chia sẻ các kết nối cơ sở dữ liệu đã thiết lập, giúp cải thiện hiệu quả sử dụng cơ sở dữ liệu và khả năng mở rộng của ứng dụng.
- Giảm tải cơ sở dữ liệu: Proxy duy trì nhóm kết nối với cơ sở dữ liệu, giảm số lượng kết nối mà cơ sở dữ liệu phải phục vụ trực tiếp, tránh tình trạng quá tải do mở đóng kết nối liên tục.
- Tăng khả năng mở rộng: Cho phép ứng dụng xử lý nhiều kết nối đồng thời hiệu quả hơn, thích hợp cho các ứng dụng có số lượng người dùng lớn hoặc thay đổi nhanh.
- Tăng khả năng phục hồi: Nếu cơ sở dữ liệu chính bị lỗi, proxy tự động kết nối lại với cơ sở dữ liệu dự phòng mà không làm gián đoạn kết nối từ ứng dụng, giảm thời gian downtime đến 66%.
- Tăng cường bảo mật: Quản lý thông tin xác thực và quyền truy cập qua AWS Secrets Manager và IAM, tránh việc nhúng thông tin đăng nhập vào mã ứng dụng.
- Quản lý dễ dàng: Proxy được AWS quản lý hoàn toàn, tự động điều chỉnh quy mô theo lượng truy cập mà không cần quản lý hạ tầng riêng.  

`Tóm lại, RDS Proxy giúp tối ưu hóa hiệu năng, bảo mật và tính sẵn sàng của ứng dụng sử dụng cơ sở dữ liệu Amazon RDS hoặc Aurora mà không cần thay đổi mã nguồn ứng dụng nhiều.`

## Automated RDS backups và manual RDS backups là gì?
- Automated Backups (Sao lưu tự động):
    - Là sao lưu do AWS RDS tự động tạo theo lịch đã định sẵn (backup window) hàng ngày.
    - Bao gồm sao lưu toàn bộ database hàng ngày và ghi lại các log giao dịch liên tục để hỗ trợ phục hồi tới bất kỳ điểm thời gian nào trong khoảng retention (Point-in-Time Recovery - PITR).
    - Các bản sao lưu tự động này được giữ trong khoảng thời gian backup retention bạn cấu hình (1 đến 35 ngày).
    - Khi xóa instance RDS, các sao lưu tự động cũng sẽ bị xóa theo mặc định (có thể cấu hình giữ lại sao lưu tự động khi xóa instance).
    - Sao lưu tự động là sao lưu dạng incremental (chỉ lưu phần dữ liệu thay đổi từ lần sao lưu trước).
- Manual Backups (DB Snapshots - sao lưu thủ công):
    - Là sao lưu người dùng chủ động tạo ra bất kỳ lúc nào bằng cách gọi API hoặc qua giao diện AWS.
    - Manual snapshots là bản sao đầy đủ (full backup) của database tại thời điểm tạo snapshot.
    - Thường sử dụng làm điểm kiểm tra (checkpoint) trước khi thực hiện các thay đổi lớn hoặc để lưu trữ dài hạn.
    - Không bị giới hạn về thời gian lưu giữ, bạn có thể giữ snapshot này lâu bao lâu tùy ý cho đến khi bạn chủ động xóa.
    - Không hỗ trợ Point-in-Time Recovery như sao lưu tự động, khi phục hồi sẽ quay về đúng trạng thái của snapshot.

## Amazon ElastiCache là gì?
Là dịch vụ lưu trữ bộ nhớ đệm trong bộ nhớ (in-memory caching) do AWS quản lý hoàn toàn, giúp cải thiện hiệu suất cho các ứng dụng bằng cách giảm độ trễ truy cập dữ liệu. ElastiCache hỗ trợ hai công nghệ phổ biến là Redis và Memcached, cung cấp tốc độ truy cập cực nhanh (độ trễ micro giây) so với truy vấn dữ liệu từ ổ đĩa hoặc cơ sở dữ liệu truyền thống.
- ElastiCache là dịch vụ bộ nhớ đệm trong bộ nhớ (in-memory cache) giúp lưu tạm thời các dữ liệu truy cập thường xuyên để trả về nhanh hơn mà không cần truy vấn trực tiếp đến database.
- Dữ liệu trong cache được lưu dưới dạng key-value, truy cập rất nhanh (độ trễ micro giây).
- ElastiCache thường dùng để cache kết quả truy vấn phức tạp, dữ liệu phiên, leaderboard theo game, hoặc các dữ liệu không thay đổi thường xuyên.
- Khi cache chưa có dữ liệu (cache miss), ứng dụng sẽ truy vấn xuống database, sau đó đẩy dữ liệu lên cache để lần sau có thể lấy nhanh.
- Khả năng mở rộng quy mô linh hoạt từ vài nodes đến hàng trăm nodes.
- Cung cấp độ sẵn sàng cao với các tính năng như Multi-AZ, cơ chế sao chép dữ liệu, failover nhanh.
- Tương thích hoàn toàn với Redis OSS và Memcached, giúp dễ dàng di chuyển từ môi trường tự quản lý.
- Hỗ trợ bảo mật mạnh mẽ như tích hợp AWS IAM, Amazon VPC, mã hóa dữ liệu khi truyền và lưu trữ.

Amazon ElastiCache là một dịch vụ bộ nhớ đệm (cache) được quản lý toàn phần trên nền tảng đám mây AWS, giúp tăng hiệu năng và giảm độ trễ của ứng dụng bằng cách lưu trữ dữ liệu trong bộ nhớ (in-memory) thay vì truy cập chậm qua ổ đĩa hoặc cơ sở dữ liệu truyền thống. ElastiCache hỗ trợ hai engine phổ biến là Redis và Memcached, tuân thủ các giao thức tương ứng, cho phép tương thích và sử dụng dễ dàng với các ứng dụng hiện có.  

- Cải thiện thời gian phản hồi và tải dữ liệu nhanh hơn nhiều với độ trễ chỉ tính bằng micro giây hoặc mili giây.  

- Giảm tải lên cơ sở dữ liệu chính, giúp ứng dụng xử lý với hiệu năng cao hơn.  

- Quản lý và vận hành bộ nhớ đệm tự động, bao gồm vá lỗi, giám sát, sao lưu và phục hồi.  

- Hỗ trợ mở rộng quy mô linh hoạt từ vài nút đến hàng trăm triệu thao tác mỗi giây.  

- Cung cấp các tính năng bảo mật (VPC, IAM) và tuân thủ các tiêu chuẩn như HIPAA, PCI DSS. 

- Ví dụ sử dụng Amazon ElastiCache:
    - Lưu bộ nhớ đệm cho ứng dụng web: Khi một trang web cần truy vấn dữ liệu người dùng hoặc kết quả tính toán phức tạp, thay vì truy vấn trực tiếp vào cơ sở dữ liệu, dữ liệu này sẽ được lưu trữ trong ElastiCache. Sự truy xuất dữ liệu từ ElastiCache rất nhanh, giúp giảm độ trễ và tăng tốc độ phản hồi trang web.
    - Quản lý phiên (session store): ElastiCache thường được dùng làm kho lưu trữ phiên cho các ứng dụng web, đặc biệt là các ứng dụng phân tán hoặc microservices cần chia sẻ trạng thái phiên giữa các thành phần khác nhau.
    - Hàng đợi tác vụ (queue): Sử dụng cấu trúc dữ liệu như danh sách trong Redis (thuộc ElastiCache) để xây dựng hàng đợi tác vụ xử lý theo thứ tự hoặc các tính năng truyền tin đảm bảo.
    - Bảng xếp hạng (leaderboard) trong game: Lưu trạng thái và điểm số người chơi trong bộ nhớ để truy cập nhanh và cập nhật liên tục.
    - Tăng tốc dữ liệu cho các ứng dụng machine learning: Lưu trữ các mô hình hoặc thông tin tạm thời giúp tối ưu thời gian đào tạo và suy luận.
    - Phân tích theo thời gian thực: Kết hợp với các dịch vụ phát trực tuyến dữ liệu (như Kinesis), ElastiCache cung cấp nơi lưu trữ dữ liệu trung gian với độ trễ thấp để phân tích nhanh.

Amazon ElastiCache thường được dùng để lưu trữ dữ liệu tạm thời như session người dùng, kết quả truy vấn cơ sở dữ liệu, hoặc các dữ liệu tính toán phức tạp nhằm tăng tốc ứng dụng web, phân tích, AI, và nhiều trường hợp cần xử lý nhanh.

## Khi nào dùng RDS proxy? khi nào dùng Amazon ElastiCache?
- Khi nào dùng Amazon RDS Proxy:
    - Ứng dụng của bạn kết nối đến cơ sở dữ liệu quan hệ trên Amazon RDS hoặc Aurora, gặp tình trạng có nhiều kết nối mở đồng thời và thường xuyên mở/đóng kết nối, gây áp lực lên database, làm giảm hiệu suất.
    - Muốn tối ưu việc quản lý kết nối đến database, giảm tải cho database bằng cách tổng hợp và chia sẻ kết nối.
    - Cần giảm thời gian chuyển đổi dự phòng (failover) cho database, tăng tính sẵn sàng và độ bền cho ứng dụng.
    - Muốn bảo mật quyền truy cập cơ sở dữ liệu tốt hơn khi tích hợp với IAM và AWS Secrets Manager, tránh phải lưu thông tin đăng nhập trong mã ứng dụng.
    - Phù hợp cho các ứng dụng có khối lượng công việc thay đổi nhiều, có thể đột ngột tăng số lượng kết nối.
    - RDS Proxy hỗ trợ linh hoạt với MySQL, PostgreSQL, MariaDB, SQL Server và Aurora.
- Khi nào dùng Amazon ElastiCache:
    - Ứng dụng yêu cầu truy xuất dữ liệu tốc độ cao với độ trễ cực thấp, như cache các kết quả truy vấn database, session của người dùng, bảng xếp hạng (leaderboard), dữ liệu tạm thời.
    - Muốn giảm tải cho hệ thống backend bằng cách lưu trữ các dữ liệu thường xuyên truy cập trong bộ nhớ đệm RAM.
    - Thích hợp với các ứng dụng web, game online, IoT, AI, các hệ thống cần xử lý thời gian thực.
    - Muốn mở rộng khả năng xử lý dữ liệu nhanh mà không làm tăng tải cho cơ sở dữ liệu chính.
    - ElastiCache cung cấp hai lựa chọn cache phổ biến là Redis (hỗ trợ tính năng nâng cao như persist, replication, Lua scripting, pub/sub) và Memcached (đơn giản, hiệu năng cao).
- Tóm tắt:
    - Dùng RDS Proxy khi bạn muốn tối ưu và quản lý kết nối tới cơ sở dữ liệu quan hệ, tăng tính sẵn sàng, bảo mật, nhất là trong môi trường nhiều kết nối mở và thay đổi lớn về số lượng kết nối.
    - Dùng ElastiCache khi bạn muốn cải thiện hiệu năng truy xuất dữ liệu bằng bộ nhớ đệm, giảm tải backend, thích hợp cho các ứng dụng cần truy cập dữ liệu cực nhanh, tần suất cao.

## Aurora Serverless v2 là gì
Là phiên bản tiếp theo của dịch vụ cơ sở dữ liệu Aurora Serverless do AWS cung cấp, mang đến khả năng tự động điều chỉnh quy mô (auto-scaling) rất linh hoạt và hiệu quả cho các cơ sở dữ liệu quan hệ trên đám mây.
- Hỗ trợ toàn bộ tính năng của Aurora: Bao gồm khả năng multi-AZ, read replicas, global database, đảm bảo độ bền và sẵn sàng cao.
- Phù hợp với nhiều khối lượng công việc: Từ các ứng dụng phát triển thử nghiệm, trang web có lưu lượng không đều, đến các ứng dụng kinh doanh quan trọng cần độ ổn định và hiệu năng cao.

**Tóm lại:** Aurora Serverless v2 là một dịch vụ cơ sở dữ liệu phi máy chủ (serverless) của AWS được xây dựng trên nền tảng Aurora, giúp tự động mở rộng quy mô tính toán và lưu trữ một cách nhanh chóng và tinh vi theo nhu cầu thực tế của ứng dụng, đồng thời tối ưu hóa chi phí và giảm bớt phức tạp trong việc quản lý cơ sở dữ liệu.



## Amazon Redshift
Là một dịch vụ kho dữ liệu (data warehouse) trên đám mây do AWS cung cấp, được quản lý hoàn toàn và có khả năng mở rộng để lưu trữ và xử lý dữ liệu lớn từ terabyte đến petabyte nhanh chóng và hiệu quả. Dưới đây là các điểm chính để bạn hiểu Redshift là gì:
- Redshift được xây dựng dựa trên nền tảng PostgreSQL nhưng tối ưu cho xử lý phân tích dữ liệu trực tuyến (OLAP - On-line Analytical Processing), không phải hệ thống giao dịch trực tuyến (OLTP).
- Dữ liệu trong Redshift được lưu trữ theo dạng cột (columnar storage), giúp tăng hiệu suất truy vấn lớn và phân tích dữ liệu nhanh hơn rất nhiều so với kiểu lưu trữ theo hàng truyền thống.
- Redshift sử dụng kiến trúc xử lý song song hàng loạt (MPP - Massively Parallel Processing), cho phép phân phối dữ liệu và tính toán trên nhiều node (máy tính nhỏ) đồng thời để tăng tốc độ xử lý truy vấn phân tích.
- Dịch vụ này quản lý toàn bộ hạ tầng, phần cứng, vá lỗi, sao lưu và khôi phục, giúp người dùng không phải lo về quản trị hệ thống mà chỉ tập trung vào phân tích dữ liệu.
- Có khả năng mở rộng quy mô dễ dàng, từ vài terabyte đến petabyte, với chi phí thấp hơn nhiều so với các kho dữ liệu truyền thống và nhiều loại dịch vụ đám mây khác.
- Redshift tích hợp sâu với các dịch vụ AWS khác, hỗ trợ truy vấn dữ liệu không chỉ trong kho mà còn trong data lake trên Amazon S3 thông qua Redshift Spectrum.
- Phù hợp để phân tích dữ liệu lớn, xây dựng báo cáo, mô hình dự đoán, và xử lý các truy vấn phức tạp trong môi trường doanh nghiệp.

**Data Warehouse (Kho dữ liệu)** là hệ thống lưu trữ và quản lý dữ liệu tập trung từ nhiều nguồn khác nhau trong doanh nghiệp, được thiết kế đặc biệt để hỗ trợ phân tích và báo cáo dữ liệu nhằm phục vụ quá trình ra quyết định.


## AWS KMS là gì?
Là dịch vụ quản lý khóa mã hóa của Amazon Web Services. Nó giúp bạn tạo, lưu trữ, kiểm soát và quản lý các khóa mã hóa (key) được dùng để mã hóa và bảo vệ dữ liệu nhạy cảm trong các ứng dụng và dịch vụ AWS.
- KMS quản lý các khóa mã hóa chính (Customer Master Keys - CMK), có thể là khóa đối xứng (symmetric) hoặc khóa bất đối xứng (asymmetric).
- Dịch vụ tích hợp với nhiều dịch vụ AWS khác, cho phép mã hóa dữ liệu dễ dàng và đảm bảo bảo mật khóa ở mức cao nhất nhờ sử dụng phần cứng bảo mật (HSM - Hardware Security Module).
- AWS KMS cho phép bạn kiểm soát truy cập khóa chi tiết và lưu lại nhật ký sử dụng khóa để phục vụ mục đích kiểm toán và tuân thủ.
- Khóa được lưu trữ bảo mật trong khu vực địa lý (region) và không cho phép xuất khẩu ra khỏi khu vực đó.
- Hỗ trợ tự động gia hạn khóa (key rotation) để đảm bảo tính an toàn lâu dài.
- AWS KMS không trực tiếp mã hóa lượng dữ liệu lớn mà thường được dùng để mã hóa các khóa dữ liệu (data keys), sau đó các data keys sẽ dùng để mã hóa dữ liệu lớn.

## AWS Secrets Manager là gì?
AWS Secrets Manager là dịch vụ quản lý thông tin nhạy cảm của AWS, giúp lưu trữ, bảo vệ và tự động xoay vòng các thông tin bí mật như mật khẩu, API keys, thông tin xác thực database hay các credentials khác trong môi trường đám mây.
- Dịch vụ tập trung quản lý vòng đời của các thông tin nhạy cảm trong hệ thống.
- Dữ liệu bí mật được mã hóa khi lưu trữ và truyền tải, bảo vệ an toàn khỏi truy cập trái phép.
- Hỗ trợ tự động hoặc tùy chỉnh quy trình xoay vòng (rotate) các thông tin nhạy cảm để tăng cường bảo mật.
- Kiểm soát truy cập chi tiết dựa trên chính sách AWS IAM và các chính sách tài nguyên.

**Feature**  
- Mã hóa và bảo vệ thông tin bí mật: Sử dụng AWS KMS để mã hóa dữ liệu.
- Tự động xoay vòng secrets: Lên lịch xoay vòng mật khẩu, token, key tự động.
- Quản lý phiên bản và lịch sử: Lưu giữ nhiều phiên bản thông tin bí mật, hỗ trợ rollback nếu cần.
- Kiểm soát truy cập chi tiết: Phân quyền người dùng và ứng dụng truy cập bí mật theo nguyên tắc ít quyền nhất.
- Tích hợp với các dịch vụ AWS: Ví dụ như Amazon RDS, Lambda, ECS để lấy thông tin bí mật một cách an toàn.
- Truy xuất thông tin qua API, AWS CLI, SDKs: Ứng dụng có thể gọi API để lấy secrets khi khởi tạo, không cần lưu credentials trong mã nguồn.

**UseCase**  
- Quản lý mật khẩu database, token API, khóa bảo mật cho ứng dụng web, microservices.
- Tự động xoay mật khẩu định kỳ giúp giảm nguy cơ bị rò rỉ hoặc tấn công từ thông tin cũ.
- Bảo mật thông tin kết nối tới các dịch vụ AWS như RDS, Redshift, giúp ứng dụng truy cập an toàn.
- Thay thế cách lưu trữ thông tin nhạy cảm không an toàn trong mã nguồn hoặc cấu hình.
- Dùng cho môi trường DevOps/CI-CD để quản lý secrets hiệu quả, kết hợp với các pipeline tự động.

## AWS Systems Manager Parameter Store là gì?
Là một dịch vụ của AWS giúp bạn quản lý và lưu trữ an toàn các dữ liệu cấu hình và thông tin nhạy cảm (như mật khẩu, chuỗi kết nối cơ sở dữ liệu, mã bản quyền, ID hình ảnh máy ảo AMI, v.v.) dưới dạng tham số (parameter).
- Lưu trữ phân cấp và an toàn: Dữ liệu được lưu theo cấu trúc phân cấp (hierarchical), có thể lưu dưới dạng plain text hoặc mã hóa (encrypted) sử dụng AWS KMS.
- Quản lý phiên bản: Parameter Store giữ được nhiều phiên bản của một tham số và bạn có thể gán nhãn cho các phiên bản đó.
- Kiểm soát truy cập chặt chẽ: Sử dụng IAM để kiểm soát ai được phép đọc, ghi hoặc thay đổi tham số.
- Tích hợp với các dịch vụ AWS khác: Bạn có thể dễ dàng truy cập Parameter Store từ EC2, Lambda, ECS, CloudFormation, CodeBuild, CodePipeline và nhiều dịch vụ khác.
- Điều phối và Automation: Parameter Store hỗ trợ sử dụng trong các workflow tự động với AWS Systems Manager như Run Command, Automation, State Manager.
- Miễn phí cho tiêu chuẩn: Có hai loại tham số, Standard (miễn phí, giới hạn kích thước và số lượng tham số) và Advanced (có phí, hỗ trợ lưu trữ tham số lớn hơn và nhiều tính năng nâng cao).

| Tiêu chí                   | AWS Systems Manager Parameter Store                  | AWS Secrets Manager                               |
|---------------------------|------------------------------------------------------|--------------------------------------------------|
| **Mục đích thiết kế**      | Lưu trữ cả cấu hình và thông tin nhạy cảm (secrets) | Tập trung quản lý thông tin nhạy cảm (secrets)  |
| **Kích thước lưu trữ**     | Standard: 4KB, Advanced: 8KB                         | Tới 64 KB                                        |
| **Tự động xoay vòng (rotate)** | Không hỗ trợ tự động xoay vòng                        | Hỗ trợ xoay vòng tự động có thể cấu hình dễ dàng |
| **Quản lý phiên bản**      | Chỉ 1 phiên bản active                                | Nhiều phiên bản tồn tại cùng lúc với nhãn trạng thái |
| **Hỗ trợ cross-account**   | Hỗ trợ nhưng cần cấu hình phức tạp hơn                | Hỗ trợ đầy đủ và thuận tiện                      |
| **Mục đích sử dụng**       | Quản lý cấu hình ứng dụng, thông tin không cần xoay vòng thường xuyên | Quản lý mật khẩu, khóa API cần bảo mật cao và thay đổi định kỳ |


## AWS Systems Manager là gì?
Là một dịch vụ quản lý toàn diện của Amazon Web Services giúp người dùng kiểm soát và tự động hóa việc vận hành, quản lý tài nguyên trong môi trường AWS và cả hệ thống on-premises (tại chỗ).
- Quản lý cấu hình và trạng thái của các máy chủ, instance EC2, và máy tại chỗ.
- Thu thập thông tin kiểm kê phần mềm (inventory) và theo dõi trạng thái hoạt động.
- Tự động áp dụng các bản vá hệ điều hành và phần mềm (Patch Manager).
- Chạy lệnh từ xa (Run Command) trên các máy được quản lý mà không cần truy cập SSH trực tiếp.
- Quản lý secrets và cấu hình an toàn qua Parameter Store.
- Giám sát, phát hiện sự cố và cảnh báo thông qua tích hợp các công cụ như CloudWatch, OpsCenter.
- Hỗ trợ vận hành hybrid cloud, quản lý tài nguyên đa nền tảng Windows, Linux và Mac.
- Tự động hóa các tác vụ bảo trì, triển khai, cập nhật giúp giảm lỗi con người và tối ưu vận hành.  
- **AWSEC2-PatchLoadBalancerInstance**: tự động thực hiện cập nhật và vá bản vá (patch) cho các instance Amazon EC2 đang được kết nối với Load Balancer

AWS Systems Manager được cài đặt một agent ([SSM Agent](./ExerciseAws.md#aws-systems-manager-agent-ssm-agent-là-gì)) trên mỗi instance để thu thập dữ liệu và thực thi các lệnh quản lý. Người dùng có thể tương tác qua giao diện Console AWS hoặc API, CLI.  

Tóm lại, AWS Systems Manager giúp đơn giản hóa và tự động hóa việc quản lý hạ tầng, nâng cao khả năng vận hành, bảo mật và tuân thủ trên quy mô lớn cho các môi trường điện toán đám mây và lai (hybrid).

## AWS Systems Manager Agent (SSM Agent) là gì?
Là phần mềm nhẹ do Amazon phát triển, chạy trên các instance Amazon EC2, thiết bị edge, máy chủ tại chỗ và các máy ảo (VM). SSM Agent cho phép AWS Systems Manager có thể quản lý, cập nhật, cấu hình và vận hành các tài nguyên này từ xa thông qua các lệnh và tài liệu mà Systems Manager gửi đến.

**Concept** 
- SSM Agent nhận các yêu cầu từ dịch vụ AWS Systems Manager trên đám mây, thực thi các lệnh như chạy script, cập nhật phần mềm, thu thập thông tin trạng thái.
- Agent gửi thông tin trạng thái và kết quả thực thi ngược trở lại AWS Systems Manager thông qua các dịch vụ nhắn tin nội bộ của AWS như ec2messages hoặc ssmmessages.
- Giúp đơn giản hóa việc quản lý và vận hành hạ tầng đa nền tảng (EC2, on-premises, edge) từ một giao diện tập trung.

**Features** 
- Chạy lệnh từ xa, chạy script trên nhiều instance cùng lúc thông qua Run Command.
- Quản lý phiên làm việc shell hay remote desktop an toàn qua Session Manager, không cần mở port SSH hoặc RDP.
- Thu thập thông tin hệ thống, phần mềm, cấu hình để quản lý inventory.
- Tự động cập nhật patch, áp dụng chính sách cấu hình, đảm bảo trạng thái desired state qua State Manager.
- Báo cáo trạng thái thực thi lệnh, tác vụ và ghi lại log.
- Hỗ trợ đa nền tảng và môi trường hybrid, multicloud.
- Tích hợp với các dịch vụ AWS như CloudWatch, CloudTrail, EventBridge để giám sát và cảnh báo.

**Use Cases** 
- Quản lý và tự động hóa các tác vụ quản trị trên hàng nghìn instance EC2 và server on-premises.
- Thực thi lệnh từ xa, chạy script hoặc cài đặt phần mềm mà không cần truy cập trực tiếp.
- Quản lý patch hệ điều hành, cập nhật bảo mật tập trung.
- Tạo session điều khiển từ xa an toàn cho các môi trường sản xuất.
- Thu thập inventory phần mềm, cấu hình để đánh giá compliance.
- Hỗ trợ vận hành hạ tầng đa cloud, hybrid cloud một cách tích hợp và tự động.

Tóm lại, SSM Agent là thành phần cốt lõi giúp AWS Systems Manager chủ động quản lý, vận hành và tự động hóa hạ tầng AWS cũng như môi trường lai hoặc đa đám mây một cách an toàn và tiện lợi.

## Standard Queue và FIFO Queue
![alt text](image-9.png)


## Encryption at rest và Encryption in transit
- Encryption in transit (mã hóa khi truyền tải)
    - Là mã hóa dữ liệu khi nó đi qua mạng (client ↔ server, EC2 ↔ RDS, user ↔ S3, v.v.).
    - Mục tiêu: ngăn kẻ tấn công nghe lén (man-in-the-middle).
    - Ví dụ: 
        - HTTPS/TLS (443) giữa trình duyệt và web server.
        - TLS/SSL khi EC2 kết nối tới RDS.
        - Kinesis, SQS, SNS cũng hỗ trợ TLS.
- Encryption at rest (mã hóa khi lưu trữ)
    - Là mã hóa dữ liệu khi nó được lưu trên đĩa hoặc storage.
    - Mục tiêu: nếu ai đó lấy được ổ cứng, snapshot, backup,… thì vẫn không đọc được dữ liệu nếu không có key.
    - Ví dụ trong AWS:
        - EBS volumes: bật EBS encryption (KMS key).
        - RDS: bật storage encryption bằng KMS key.
        - S3: bật SSE (server-side encryption) — SSE-S3, SSE-KMS, SSE-C.
        - DynamoDB: encryption at rest bật mặc định.

## ACM, TLS và SSL
- AWS Certificate Manager (ACM) là gì?
    - Là dịch vụ AWS để quản lý chứng chỉ số (SSL/TLS certificates).
    - Bạn có thể: 
        - Provision (xin chứng chỉ miễn phí do Amazon cấp cho domain của bạn).
        - Manage (tự động renew chứng chỉ).
        - Deploy (gắn chứng chỉ vào dịch vụ như ALB, CloudFront, API Gateway, v.v.).
- Khác nhau giữa TLS và SSL (Thực ra, TLS là phiên bản mới hơn của SSL.)
    - SSL (Secure Sockets Layer): giao thức cũ, ra đời từ thập niên 90 (SSL 2.0, 3.0).
    - TLS (Transport Layer Security): phiên bản nâng cấp & an toàn hơn của SSL. TLS 1.2, TLS 1.3 đang được dùng phổ biến.


## AWS Snowball là gì?
Là một dịch vụ của Amazon Web Services (AWS) giúp truyền tải dữ liệu quy mô lớn từ môi trường on-premises (tại chỗ) lên đám mây AWS hoặc ngược lại bằng cách sử dụng các thiết bị vật lý được bảo mật cao. Thay vì truyền dữ liệu qua mạng internet – có thể mất nhiều thời gian và tốn kém chi phí – AWS Snowball cho phép bạn tải dữ liệu vào thiết bị do AWS cung cấp, sau đó gửi thiết bị đó về AWS để dữ liệu được nhập trực tiếp vào dịch vụ lưu trữ Amazon S3.
- Thiết bị có khả năng lưu trữ lớn, lên đến hàng chục terabyte (ví dụ Snowball thường có dung lượng khoảng 80TB) hoặc thậm chí petabyte (dòng Snowmobile).
- Giải pháp lý tưởng cho việc di chuyển dữ liệu lớn, như kho lưu trữ, sao lưu, bộ dữ liệu phân tích, dữ liệu máy IoT, video đa phương tiện...
- An toàn và bảo mật cao với thiết bị được niêm phong, mã hóa dữ liệu.
- Tiết kiệm chi phí và tăng tốc độ truyền dữ liệu hơn so với truyền qua Internet có băng thông thấp.
- Cung cấp kèm công cụ quản lý dữ liệu và tích hợp với AWS OpsHub để dễ dàng quản lý và truyền dữ liệu.


## AWS OpsHub là gì?
Là một phần mềm giao diện đồ họa do AWS cung cấp để quản lý và vận hành các thiết bị của dòng AWS Snow Family như Snowball Edge và Snowcone một cách dễ dàng trên máy tính cá nhân.
- Giao diện trực quan giúp người dùng quản lý thiết bị mà không cần sử dụng dòng lệnh phức tạp.
- Unlock và cấu hình thiết bị Snowball Edge, Snowcone nhanh chóng.
- Truyền tải, sao chép dữ liệu với thao tác kéo thả đơn giản.
- Khởi chạy và quản lý các phiên bản Amazon EC2 tương thích trên thiết bị Snowball Edge.
- Giám sát các chỉ số thiết bị như dung lượng lưu trữ, trạng thái hoạt động của các instance.
- Hỗ trợ tự động hóa các tác vụ quản lý thông qua AWS Systems Manager.
- Quản lý người dùng và quyền truy cập thông qua AWS IAM.
- Có thể tạo profile lưu trữ thông tin đăng nhập để tiện truy cập lần sau.



## AWS Identity and Access Management (IAM) là gì?
Là dịch vụ quản lý danh tính và truy cập của Amazon Web Services. IAM cho phép bạn kiểm soát một cách bảo mật ai (người dùng, nhóm, dịch vụ) có quyền truy cập vào các tài nguyên AWS và có thể thực hiện những hành động nào trên tài nguyên đó.
- Quản lý người dùng và nhóm: Bạn có thể tạo tài khoản người dùng AWS riêng biệt, nhóm người dùng và phân quyền cụ thể cho từng cá nhân hoặc nhóm.
- Phân quyền chi tiết: IAM cho phép gán quyền truy cập rất cụ thể đến từng dịch vụ AWS, từng tài nguyên và từng hành động (ví dụ: quyền đọc, ghi hoặc xóa dữ liệu trong một bucket S3).
- Sử dụng IAM Role: Roles cho phép các dịch vụ AWS hoặc ứng dụng tạm thời nhận quyền truy cập mà không cần dùng thông tin đăng nhập cố định, giúp bảo mật và linh hoạt hơn.
- Hỗ trợ xác thực đa yếu tố (MFA): Tăng cường bảo mật tài khoản bằng cách yêu cầu xác thực hai lớp.
- Liên kết các danh tính từ hệ thống bên ngoài: IAM hỗ trợ liên kết người dùng từ các nhà cung cấp danh tính (Identity Providers) như Google, Facebook hoặc Microsoft [Active Directory](./ExerciseAws.md#active-directory-là-gì) để truy cập tài nguyên AWS.
- Kiểm soát và giám sát: IAM kết hợp với các dịch vụ như AWS CloudTrail để ghi lại các hoạt động truy cập và thao tác trên tài nguyên, phục vụ mục đích kiểm toán và bảo mật.
- Miễn phí sử dụng: IAM là dịch vụ miễn phí trong AWS, bạn chỉ trả phí cho các dịch vụ AWS khác khi sử dụng.

Các thuộc tính chính:
- User (Người dùng)
    - Đại diện cho một cá nhân hoặc dịch vụ sử dụng tài nguyên AWS.
    - Có thể được cấp thông tin đăng nhập như mật khẩu, access key để truy cập AWS.
    - Có thể thuộc về một hoặc nhiều nhóm (Group).
- Group (Nhóm)
    - Là tập hợp các user có cùng quyền truy cập.
    - Giúp quản lý quyền dễ dàng hơn khi phân quyền theo nhóm thay vì từng user.
- Role (Vai trò)
    - Là tập hợp các quyền được gán cho một thực thể không phải user cụ thể, thường dùng để cấp quyền tạm thời cho dịch vụ hoặc ứng dụng.
    - Không có thông tin đăng nhập cố định mà sử dụng credential tạm thời.
    - Có thể được các dịch vụ AWS hoặc người dùng khác "assume" để thực thi nhiệm vụ.
- Policy (Chính sách)
    - Là tập tin JSON định nghĩa quyền truy cập cụ thể đến tài nguyên AWS.
    - Có thể gán cho User, Group hoặc Role để phân quyền.
    - Bao gồm hai loại chính:
        - Identity-based policies: Gán trực tiếp cho user, group, role.
        - Resource-based policies: Gán trực tiếp cho tài nguyên (ví dụ như S3 bucket).
- Permissions Boundary (Ranh giới quyền hạn)
    - Giới hạn mức độ quyền cao nhất mà một user hoặc role có thể có, giúp kiểm soát an toàn phân quyền.
- Temporary Security Credentials (Thông tin chứng thực tạm thời)
    - Cho phép cấp các credential có thời hạn sử dụng ngắn, thường dùng trong roles hoặc kết nối liên tài khoản.
- Multi-Factor Authentication (MFA)
    - Tăng cường bảo mật đăng nhập bằng xác thực hai yếu tố.
- Identity Federation (Liên kết danh tính)
    - Cho phép sử dụng các danh tính bên ngoài như Google, Microsoft AD để truy cập vào tài nguyên AWS bằng credential tạm thời.
- Audit and Monitoring (Theo dõi và kiểm tra)
    - Kết hợp với AWS CloudTrail để ghi lại các hoạt động truy cập và thay đổi cấu hình trên tài khoản AWS.


## Amazon S3 là gì?
Amazon S3 (Amazon Simple Storage Service) là dịch vụ lưu trữ đám mây của Amazon Web Services (AWS) cung cấp khả năng lưu trữ đối tượng (object storage) với độ bền, độ sẵn sàng và khả năng mở rộng cao. Dữ liệu được lưu trữ dưới dạng các đối tượng trong các bucket (thùng chứa).

Các thuộc tính chính của Amazon S3:
- [Storage Classes](./ExerciseAws.md#các-kiểu-lưu-trữ-của-amazon-s3-storage-classes) (Lớp lưu trữ):
    - S3 Standard: Phù hợp dữ liệu truy cập thường xuyên, độ sẵn sàng và độ bền cao.
    - S3 Intelligent-Tiering: Tự động chuyển đổi giữa các lớp lưu trữ dựa trên thói quen truy cập để tối ưu chi phí.
    - S3 Standard-IA (Infrequent Access): Cho dữ liệu ít truy cập nhưng cần truy cập nhanh khi cần.
    - S3 One Zone-IA: Lưu từ trong một vùng duy nhất, chi phí thấp hơn, phù hợp dữ liệu không quá quan trọng.
    - S3 Glacier & Glacier Deep Archive: Lưu trữ dài hạn với chi phí thấp, thời gian truy xuất dữ liệu lâu hơn.
- Đối tượng lưu trữ (Object):
    - Bao gồm dữ liệu thực tế, metadata và một khóa duy nhất để truy cập.
    - Có thể lưu trữ các loại dữ liệu bất kỳ, từ file hình ảnh, video, bản ghi log, đến sao lưu dữ liệu.
- Bucket:
    - Là container dùng để lưu trữ các đối tượng. Bucket có thể được cấu hình quyền truy cập, vùng lưu trữ (region), và quản lý vòng đời dữ liệu.
- Tính sẵn sàng và độ bền:
    - Amazon S3 cung cấp độ bền lên đến 99.999999999% (11 số 9) nhờ nhân bản dữ liệu trên nhiều thiết bị và vùng sẵn sàng cao.
    - Có thỏa thuận cấp độ dịch vụ (SLA) đảm bảo 99,9% thời gian hoạt động.
- Bảo mật:
    - Hỗ trợ mã hóa dữ liệu ở hai dạng: mã hóa phía server (SSE) và mã hóa phía client (CSE).
        ![alt text](image-2.png)
        - Mã hóa phía máy chủ (Server-Side Encryption - SSE):
            - Dữ liệu được mã hóa ngay trước khi lưu vào hệ thống đám mây AWS và giải mã khi người dùng truy xuất.
            - Có 3 phương thức chính:
                - SSE-S3: AWS tự quản lý khóa mã hóa và thực hiện mã hóa dữ liệu với thuật toán AES-256. Đây là lựa chọn mặc định, tiện lợi cho người dùng không muốn quản lý khóa.
                - SSE-KMS: Sử dụng AWS Key Management Service (AWS KMS) để quản lý khóa mã hóa, có thêm lớp kiểm soát truy cập và quyền quản lý khóa.
                - SSE-C: Khách hàng tự quản lý khóa mã hóa riêng, AWS chỉ thực hiện công việc mã hóa và giải mã khi có khóa hợp lệ được cung cấp trong mỗi yêu cầu. Trong phương pháp này, AWS không lưu trữ khóa của bạn, đảm bảo quyền kiểm soát khóa hoàn toàn thuộc về khách hàng. Đòi hỏi sử dụng HTTPS để bảo vệ khóa truyền tải.
        - Mã hóa phía khách hàng (Client-Side Encryption - CSE):
            - Dữ liệu được khách hàng mã hóa ngay trên thiết bị trước khi tải lên S3.
            - Khách hàng chịu trách nhiệm quản lý quá trình mã hóa, giải mã, và quản lý khóa.
            - AWS chỉ lưu trữ dữ liệu đã được mã hóa, không biết khóa hay dữ liệu gốc.
        - Mã hóa trong quá trình truyền (Encryption in Transit):
            - Dữ liệu truyền qua Internet hoặc mạng nội bộ được bảo vệ bằng giao thức HTTPS (SSL/TLS) để ngăn chặn nghe lén và chỉnh sửa dữ liệu khi truyền.
    - Tích hợp với AWS IAM để quản lý quyền truy cập chi tiết.
    - Hỗ trợ thiết lập kiểm soát truy cập, các chính sách Bucket Policy, ACL.
- Quản lý vòng đời (Lifecycle Management):
    - Cho phép tự động chuyển đổi dữ liệu giữa các lớp lưu trữ hoặc tự động xóa dữ liệu theo chính sách định trước.
- Tích hợp đa dịch vụ:
    - Amazon S3 có thể kết hợp với các dịch vụ AWS khác như CloudFront (CDN), Lambda (xử lý dữ liệu sự kiện), Athena (truy vấn dữ liệu), Snowball (di chuyển dữ liệu)...
- Khả năng mở rộng vô hạn:
    - Không giới hạn dung lượng lưu trữ hoặc số lượng đối tượng, phù hợp từ lưu trữ dữ liệu nhỏ đến quy mô petabyte.

- **S3 Object Lock là gì?**  
Là một tính năng của Amazon S3 giúp bạn bảo vệ dữ liệu tránh bị xóa hoặc ghi đè trong một khoảng thời gian xác định hoặc vô thời hạn, theo mô hình WORM (Write Once, Read Many) - nghĩa là ghi một lần, đọc nhiều lần.
    - Retention Mode (Chế độ giữ lại dữ liệu):
        - Governance mode: Người dùng thông thường không thể xóa hay ghi đè object khi đang trong thời gian giữ, nhưng người dùng có quyền đặc biệt có thể bỏ qua và chỉnh sửa. Phù hợp để ngăn chặn thao tác vô tình hoặc không có quyền.
        - Compliance mode: Mức độ bảo vệ cao nhất, không ai có thể thay đổi hoặc xóa object trong thời gian giữ, kể cả tài khoản root. Thường dùng để tuân thủ các quy định pháp lý.
    - Legal Hold (Khóa hợp pháp):
        - Khóa object vô thời hạn, không có ngày hết hạn và chỉ có thể được bỏ thủ công. Giúp bảo vệ dữ liệu trong các trường hợp như các vụ kiện pháp lý.

- **S3 Inventory là gì?**  
    Amazon S3 Inventory là một tính năng trong Amazon S3 giúp tạo các báo cáo chi tiết về các đối tượng (objects) trong bucket S3 theo định kỳ. Các báo cáo này cung cấp thông tin về thuộc tính của từng đối tượng như khóa (key), kích thước, loại lưu trữ, trạng thái mã hóa, thông tin phiên bản, và nhiều thuộc tính khác, giúp người dùng theo dõi, quản lý và tối ưu hóa dữ liệu trong S3 dễ dàng hơn.
    - Feature  
        - Tạo báo cáo hàng ngày hoặc hàng tuần.
        - Bao gồm các thông tin metadata chi tiết của đối tượng trong bucket.
        - Hỗ trợ xuất báo cáo dưới dạng file CSV, ORC hoặc Parquet.
        - Giúp rà soát dữ liệu để phục vụ các mục đích bảo trì, tuân thủ chính sách hoặc phân tích dữ liệu.
        - Tích hợp dễ dàng với các công cụ phân tích dữ liệu như Amazon Athena, AWS Glue.
    - Usecase  
        - Kiểm tra xem các object trong bucket có được mã hóa theo chuẩn hay không.
        - Quản lý và phân tích chi phí lưu trữ dựa trên lớp lưu trữ và kích thước dữ liệu.
        - Xác định các đối tượng đã bị xóa hoặc chưa được sao lưu đúng cách.

- **S3 Batch Operations là gì?**
    Amazon S3 Batch Operations là một tính năng quản lý dữ liệu của Amazon S3, cho phép thực hiện các thao tác hàng loạt trên hàng triệu đến hàng tỷ đối tượng (objects) trong bucket S3 chỉ với vài cú nhấp chuột hoặc một yêu cầu API duy nhất.
    - Feature  
        - Thực hiện các thao tác quy mô lớn như sao chép đối tượng giữa các bucket hoặc vùng lưu trữ.
        - Thay đổi hoặc cập nhật metadata, gán thẻ (tag) cho nhiều đối tượng cùng lúc.
        - Sửa đổi quyền truy cập (Access Control List - ACL) cho nhiều đối tượng.
        - Khôi phục đối tượng đã lưu trữ từ Amazon S3 Glacier.
        - Kích hoạt hàm AWS Lambda cho từng đối tượng để xử lý tùy chỉnh.
    - Usecase  
        - Sao chép hàng triệu đối tượng từ bucket ở một vùng sang vùng khác để giảm độ trễ hoặc tuân thủ quy định.
        - Thêm thẻ metadata cho toàn bộ đối tượng trong bucket để phục vụ quản lý và phân tích.
        - Gọi hàm Lambda để chuyển đổi định dạng ảnh, video hoặc kiểm tra dữ liệu hàng loạt.
        - Khôi phục hàng loạt đối tượng đã lưu trữ dài hạn trong S3 Glacier khi cần truy cập.

- **Multi-Region Access Points là gì?**  
    Là một tính năng của Amazon S3 cho phép tạo một điểm truy cập (endpoint) toàn cầu duy nhất để ứng dụng có thể truy cập dữ liệu được lưu trữ trên các bucket S3 phân bố ở nhiều khu vực địa lý (AWS Regions) khác nhau.  
    - Cung cấp một endpoint toàn cầu đại diện cho tập hợp các bucket S3 ở nhiều vùng khác nhau.
    - Tự động định tuyến các yêu cầu truy cập dữ liệu đến bucket S3 gần nhất với client để giảm độ trễ và tăng tốc hiệu suất.  
    - Hỗ trợ tính năng chuyển hướng (failover) dữ liệu giữa các vùng nếu xảy ra sự cố hoặc gián đoạn tại một khu vực.  
    - Tích hợp với AWS Global Accelerator để tối ưu việc truyền dữ liệu qua mạng AWS toàn cầu thay vì qua internet công cộng.
    - Giúp xây dựng ứng dụng phân tán đa vùng đơn giản hơn, giảm độ phức tạp trong việc quản lý endpoint và replication.
    - Cho phép kiểm soát chính sách truy cập và theo dõi trung tâm qua giao diện quản lý S3 Multi-Region Access Points.

- **CRR (Cross-Region Replication) là gì?**

    - Cross-Region Replication (CRR): tính năng của S3 để tự động replicate object từ 1 bucket ở Region A sang bucket ở Region B.
    - Giúp đảm bảo dữ liệu luôn đồng bộ ở nhiều region, hỗ trợ HA & DR.
    - Có thể kết hợp với MRAP để vừa có routing thông minh, vừa có dữ liệu đầy đủ ở mọi region.

- **S3 Storage Lens dashboard**
Amazon S3 Storage Lens là công cụ phân tích lưu trữ toàn diện của AWS, cung cấp một dashboard tương tác trên bảng điều khiển S3, giúp người dùng quan sát và hiểu rõ xu hướng, hoạt động và cách sử dụng lưu trữ trên Amazon S3.
    - Cung cấp hơn 60 chỉ số (metrics) liên quan đến sử dụng lưu trữ và hoạt động, bao gồm cả miễn phí (free) và nâng cao (advanced).
    - Hiển thị dữ liệu lịch sử trong 14 ngày (miễn phí) hoặc lên đến 15 tháng (khi sử dụng advanced metrics).
    - Cho phép lọc và phân tích dữ liệu theo nhiều tiêu chí như tổng hợp, tối ưu chi phí, bảo vệ dữ liệu, quản lý truy cập, hiệu năng, hay sự kiện.
    - Hỗ trợ cách nhìn sâu hơn vào prefix (đường dẫn trong bucket) để xác định các prefix lớn nhất, phát triển nhanh hoặc truy cập nhiều nhất.
    - Cung cấp các đề xuất giúp tối ưu hóa chi phí lưu trữ và bảo vệ dữ liệu an toàn hơn.
    - Hỗ trợ xuất dữ liệu metrics sang file CSV hoặc Parquet để phân tích chuyên sâu.
    - Tích hợp với Amazon CloudWatch để tạo cảnh báo dựa trên các metrics.
    - Hỗ trợ quản lý thống kê ở cấp tổ chức (AWS Organizations), tài khoản, bucket và prefix.

## Các kiểu lưu trữ của Amazon S3 (Storage Classes)
1. S3 Standard
    - Dành cho dữ liệu được truy cập thường xuyên.
    - Độ sẵn sàng và độ bền cao, độ trễ thấp.
    - Thích hợp cho ứng dụng, website, và dữ liệu cần truy cập nhanh.
2. S3 Intelligent-Tiering
    - Tự động di chuyển dữ liệu giữa các lớp lưu trữ dựa trên thói quen truy cập để tối ưu chi phí.
    - Phù hợp với dữ liệu có kiểu truy cập không xác định hoặc thay đổi theo thời gian.
3. S3 Standard-Infrequent Access (S3 Standard-IA)
    - Dành cho dữ liệu ít truy cập nhưng cần độ bền và sẵn sàng cao.
    - Chi phí lưu trữ thấp hơn S3 Standard nhưng có phí truy xuất.
4. S3 One Zone-Infrequent Access (S3 One Zone-IA)
    - Dữ liệu lưu trữ trong một vùng duy nhất (AZ), chi phí thấp hơn Standard-IA.
    - Dùng cho dữ liệu ít quan trọng chưa cần sao lưu đa vùng.
5. S3 Glacier Instant Retrieval
    - Lưu trữ dữ liệu lâu dài nhưng cần truy cập ngay lập tức với độ trễ rất thấp.
    - Chi phí giữa S3 Standard-IA và các lớp Glacier truyền thống.
6. S3 Glacier Flexible Retrieval (trước đây gọi là S3 Glacier)
    - Lưu trữ dữ liệu lâu dài với chi phí lưu trữ thấp.
    - Thời gian truy xuất từ vài phút đến vài giờ.
7. S3 Glacier Deep Archive
    - Lớp lưu trữ rẻ nhất dành cho dữ liệu lưu trữ lâu dài, gần như không truy cập.
    - Thời gian truy xuất lâu, từ 12 giờ trở lên.


## Amazon Security Lake là gì?
Là một dịch vụ của AWS giúp tự động thu thập, chuẩn hóa và lưu trữ dữ liệu bảo mật từ nhiều nguồn khác nhau như môi trường AWS, nhà cung cấp SaaS, môi trường tại chỗ và các đám mây khác vào một hồ dữ liệu bảo mật chuyên dụng.
- Tập trung dữ liệu bảo mật: Tự động thu thập và hợp nhất dữ liệu bảo mật từ nhiều nguồn vào một kho dữ liệu duy nhất được lưu trữ trong tài khoản AWS của khách hàng.
- Chuẩn hóa dữ liệu: Dữ liệu được chuyển đổi sang định dạng tiêu chuẩn mở Open Cybersecurity Schema Framework (OCSF), giúp dễ dàng phân tích và xử lý.
- Lưu trữ tối ưu: Sử dụng Amazon S3 và AWS Lake Formation để lưu trữ, quản lý và kiểm soát dữ liệu bảo mật toàn diện.
- Tăng cường khả năng quan sát và phân tích: Kết hợp với các công cụ phân tích của AWS như Amazon Athena, Amazon OpenSearch, Amazon SageMaker cùng với các giải pháp bên thứ ba như Splunk, Sumo Logic,... để hỗ trợ phân tích sâu các sự kiện bảo mật.
- Hỗ trợ môi trường đa đám mây và lai: Amazon Security Lake giúp nâng cao năng lực bảo mật trên nhiều môi trường khác nhau, tạo khả năng quan sát bảo mật toàn diện hơn.

## AWS Organizations là gì?
AWS Organizations là một dịch vụ quản lý đa tài khoản AWS, cho phép doanh nghiệp tập trung quản lý và điều hành nhiều tài khoản AWS từ một vị trí trung tâm. Với AWS Organizations, bạn có thể dễ dàng quản lý hóa đơn, thiết lập chính sách bảo mật và kiểm soát quyền truy cập cho tất cả các tài khoản trong tổ chức. Đây là công cụ giúp tổ chức kiểm soát môi trường AWS quy mô lớn hiệu quả, bao gồm việc tạo nhóm tài khoản, áp dụng chính sách và tối ưu chi phí.

So sánh ngắn gọn AWS Organizations và Amazon Security Lake:
| Tiêu chí              | AWS Organizations                                      | Amazon Security Lake                                   |
|----------------------|--------------------------------------------------------|-------------------------------------------------------|
| **Mục đích chính**     | Quản lý nhiều tài khoản AWS một cách tập trung         | Tập trung thu thập và phân tích dữ liệu bảo mật       |
| **Chức năng**          | Quản lý tài khoản, chính sách bảo mật, kiểm soát chi phí | Chuẩn hóa, lưu trữ và phân tích dữ liệu bảo mật từ nhiều nguồn |
| **Đối tượng sử dụng**  | Doanh nghiệp có nhiều tài khoản AWS cần quản lý tập trung | Nhóm bảo mật và quản trị muốn nâng cao quan sát và phân tích sự cố |
| **Phạm vi hoạt động**  | Quản trị toàn bộ môi trường AWS                         | Tập trung vào dữ liệu bảo mật và phát hiện mối đe dọa |
| **Loại dữ liệu xử lý** | Thông tin về tài khoản, chính sách, thanh toán          | Logs, sự kiện bảo mật, cảnh báo từ nhiều nguồn        |


Tóm lại, AWS Organizations hỗ trợ quản lý hạ tầng và tài khoản AWS trên quy mô lớn, trong khi Amazon Security Lake tập trung vào việc quản lý và phân tích dữ liệu bảo mật để nâng cao an ninh cho tổ chức.

## AWS Glue là gì?
Là một dịch vụ tích hợp dữ liệu phi máy chủ (serverless) do Amazon Web Services cung cấp, chuyên dùng cho quy trình Extract, Transform, Load (ETL) – tức là trích xuất dữ liệu từ nguồn, chuyển đổi dữ liệu theo yêu cầu và tải vào kho dữ liệu đích để phục vụ cho phân tích và xử lý tiếp theo.
- Serverless: Không cần quản lý hạ tầng, tự động mở rộng dựa trên khối lượng công việc.
- Tự động phát hiện schema: Glue crawler quét các nguồn dữ liệu, tự động xác định định dạng và cấu trúc dữ liệu.
    - AWS Glue Crawler là một thành phần trong dịch vụ AWS Glue giúp tự động phát hiện và phân loại dữ liệu trong các nguồn dữ liệu như Amazon S3, Amazon RDS hoặc các cơ sở dữ liệu khác. Crawler sẽ quét dữ liệu, xác định cấu trúc schema (tên bảng, cột, kiểu dữ liệu,...) và lưu thông tin này vào Glue Data Catalog dưới dạng các bảng metadata.
        - Tự động phát hiện schema: Quét dữ liệu để tìm khảo cấu trúc mới hoặc thay đổi schema, tự động cập nhật metadata.
        - Tích hợp Data Catalog: Lưu trữ metadata đã phát hiện vào Glue Data Catalog giúp các công cụ như Athena, Redshift Spectrum, hoặc Glue Jobs có thể truy vấn dữ liệu dễ dàng.
        - Hỗ trợ nhiều nguồn dữ liệu: S3, RDS, JDBC, DynamoDB,...
        - Tạo và cập nhật bảng tự động: Giúp quá trình ETL thuận tiện hơn mà không cần tạo schema thủ công.
        - Lịch trình quét dữ liệu: Có thể đặt lịch chạy định kỳ theo nhu cầu.
- Quản lý metadata: Lưu trữ metadata trong Glue Data Catalog giúp tổ chức, truy vấn và quản lý dữ liệu dễ dàng.
    - AWS Glue Data Catalog là một kho lưu trữ metadata tập trung, nơi lưu giữ thông tin về cấu trúc dữ liệu (schema), vị trí, định nghĩa bảng, cột và các thuộc tính liên quan đến dữ liệu trong các nguồn dữ liệu khác nhau của doanh nghiệp. Data Catalog giúp người dùng dễ dàng khám phá, quản lý và truy vấn dữ liệu thông qua một giao diện thống nhất.
        - Lưu trữ thông tin metadata để các công cụ như AWS Glue ETL Jobs, Amazon Athena, Amazon Redshift Spectrum có thể truy cập và xử lý dữ liệu một cách hiệu quả.
        - Hỗ trợ quản lý phiên bản, theo dõi sự thay đổi của dữ liệu theo thời gian.
        - Tích hợp dữ liệu từ nhiều nguồn phân tán, cung cấp cái nhìn thống nhất cho dữ liệu trong doanh nghiệp.
        - Tự động cập nhật metadata khi có sự thay đổi schema từ các Glue Crawlers hoặc thao tác thủ công.
- Hỗ trợ mã tự sinh: Tự động tạo mã ETL bằng ngôn ngữ Scala hoặc Python, người dùng có thể tùy chỉnh.
- Lập lịch và giám sát: Có công cụ lập lịch, quản lý, giám sát, retry khi lỗi công việc ETL.
- Tích hợp đa dạng: Kết nối dễ dàng với nhiều nguồn dữ liệu khác nhau trên AWS như S3, RDS, Redshift, DynamoDB, và nhiều dịch vụ khác.
- Ứng dụng:
    - Chuẩn bị và transform dữ liệu cho phân tích dữ liệu lớn, machine learning.
    - Tự động hóa quy trình di chuyển và tổ chức dữ liệu từ nhiều nguồn đến kho dữ liệu đích.
    - Tạo các pipelines ETL phức tạp mà không cần quản lý hạ tầng máy chủ.

---

# `Domain 2: Design Resilient Architectures (26% of scored content)`
## Amazon Data Lifecycle Manager là gì?
Là một dịch vụ tự động hóa quản lý vòng đời dữ liệu dành cho Amazon Elastic Block Store (EBS) Snapshots và Amazon Machine Images (AMI) dựa trên EBS. Dịch vụ này cho phép bạn tạo các chính sách để tự động hóa việc tạo, lưu giữ và xóa các bản sao snapshot và AMI theo lịch trình định sẵn.
- Giúp tự động hóa việc sao lưu dữ liệu block storage theo các chính sách người dùng thiết lập, như tần suất sao lưu hàng ngày, hàng tuần, và giới hạn thời gian lưu giữ.
- Cung cấp giao diện đồ họa dễ sử dụng, không cần viết script phức tạp, giảm thiểu lỗi do thao tác thủ công.
- Hỗ trợ tạo các snapshot ứng dụng nhất quán bằng cách chạy các script trước và sau khi chụp snapshot để đồng bộ dữ liệu.
- Kết hợp với Amazon CloudWatch và AWS CloudTrail để theo dõi, báo cáo và cảnh báo về trạng thái các chính sách snapshot.
- Giúp giảm chi phí lưu trữ bằng cách tự động xóa các snapshot và AMI hết hạn.
- Hỗ trợ tạo chính sách linh hoạt áp dụng cho nhiều loại tài nguyên: từng volume EBS riêng lẻ, nhóm volume EBS gắn trên EC2 hoặc toàn bộ instance EC2.
- Có thể tạo các chính sách event-based để tự động sao chép snapshot sang các tài khoản AWS khác và mã hóa snapshot bằng các khóa AWS KMS khác nhau.


## Sự khác nhau giữa Security Group (SG) và Network ACL (NACL) trong AWS là:
| Tiêu chí               | Security Group (SG)                                   | Network ACL (NACL)                                      |
|-----------------------|-----------------------------------------------------|--------------------------------------------------------|
| **Mức áp dụng**         | Ở cấp độ instance (EC2, ENI)                         | Ở cấp độ subnet                                         |
| **Kiểu trạng thái**     | Stateful (có trạng thái)                             | Stateless (không giữ trạng thái)                         |
| **Quy tắc cho phép/block** | Chỉ hỗ trợ các quy tắc cho phép (allow rules)         | Hỗ trợ cả quy tắc cho phép và từ chối (allow và deny)   |
| **Mặc định luật**       | Chặn tất cả inbound, cho phép tất cả outbound         | Mặc định cho phép inbound và outbound                  |
| **Cách xử lý lưu lượng** | Nếu cho phép inbound, tự động cho phép lưu lượng outbound liên quan | Lưu lượng inbound và outbound phải được phép riêng biệt |
| **Thứ tự xử lý quy tắc** | Tất cả quy tắc được áp dụng đồng thời, không phân thứ tự priority | Các quy tắc được xử lý theo số thứ tự (từ thấp đến cao), áp dụng ngay khi thỏa mãn |
| **Số lượng quy tắc tối đa** | Lên đến hơn 500 quy tắc                              | Tối đa khoảng 20 quy tắc                                 |
| **Chặn IP cụ thể**      | Không thể chặn IP cụ thể                              | Có thể chặn IP cụ thể bằng deny rules                    |
| **Ứng dụng phổ biến**   | Bảo vệ từng instance, kiểm soát truy cập cụ thể     | Bảo vệ toàn subnet, tạo lớp bảo vệ mạng rộng hơn         |
| **Áp dụng khi**         | Gắn trực tiếp vào các tài nguyên (EC2, ENI)           | Gắn vào subnet và tự động áp dụng cho tất cả instances trong subnet |


Tóm tắt: 
- Security Group giống như firewall cá nhân cho các instance, theo trạng thái (stateful) nên dễ quản lý cho các instance cụ thể.

- Network ACL là firewall cấp subnet, không theo trạng thái (stateless), hỗ trợ deny rule, giúp lọc lưu lượng trước khi đến các instance.

Thông thường, traffic đi từ Internet vào instance sẽ được kiểm tra qua Network ACL trước, rồi đến Security Group.


## AWS Lake Formation là gì?
Là một dịch vụ của Amazon Web Services giúp bạn dễ dàng thiết lập, bảo mật và quản lý một hồ dữ liệu (data lake) an toàn trên đám mây AWS trong thời gian ngắn. Hồ dữ liệu là nơi tập trung lưu trữ có chọn lọc các dữ liệu của bạn, bao gồm cả dữ liệu gốc và các dữ liệu đã được xử lý chuẩn bị cho phân tích.
- Thiết lập hồ dữ liệu nhanh chóng: Giúp thu thập, di chuyển và tổ chức dữ liệu từ nhiều nguồn đến Amazon S3 với quy trình tự động và quản lý metadata.
- Bảo mật và quản lý quyền truy cập: Cung cấp kiểm soát quyền truy cập tập trung, chi tiết đến cấp bảng, cột hay hàng trong dữ liệu, giúp tuân thủ các chính sách bảo mật phức tạp.
- Chuẩn hóa dữ liệu: Tự động làm sạch, phân loại và chuẩn hóa dữ liệu bằng các thuật toán máy học.
- Quản lý metadata: Sử dụng AWS Glue Data Catalog làm trung tâm quản lý metadata cho hồ dữ liệu.
- Tích hợp với các dịch vụ phân tích: Người dùng có thể truy cập dữ liệu qua nhiều công cụ như Amazon Athena, Amazon Redshift, AWS Glue, Amazon QuickSight, và các dịch vụ ML như SageMaker.


## Amazon Quantum Ledger Database (QLDB) là gì?
Là một cơ sở dữ liệu sổ cái được quản lý hoàn toàn do Amazon phát triển, thiết kế đặc biệt để cung cấp một lịch sử minh bạch, không thể thay đổi và có thể kiểm chứng bằng mật mã cho mọi thay đổi dữ liệu trong ứng dụng của bạn.
- Immutable Ledger (Sổ cái không thay đổi): Mọi thay đổi đều được ghi lại trong một nhật ký (journal) theo kiểu append-only, không thể sửa đổi hoặc xóa bỏ, giúp đảm bảo tính toàn vẹn dữ liệu.
- Cryptographically Verifiable: QLDB sử dụng các hàm băm mật mã để đảm bảo rằng lịch sử dữ liệu không bị giả mạo hoặc thay đổi.
- Giao dịch ACID: Đảm bảo các giao dịch có tính nguyên tử, nhất quán, cô lập và bền vững, giúp dữ liệu luôn đáng tin cậy.
- Quản lý hoàn toàn: Là dịch vụ được quản lý, không cần vận hành hay bảo trì cơ sở dữ liệu phức tạp.
- Phù hợp với các ứng dụng cần sổ cái: Như quản lý giao dịch tài chính, hệ thống ghi nhận, chuỗi cung ứng, quản lý hồ sơ nhân sự hay bất kỳ nơi nào cần lưu trữ lịch sử thay đổi dữ liệu minh bạch.

Ứng dụng điển hình:
- Theo dõi giao dịch tài chính, đảm bảo không bị giả mạo.
- Lưu trữ lịch sử cập nhật hồ sơ khách hàng, lương bổng.
- Quản lý dữ liệu chuỗi cung ứng, logistics minh bạch và không thể sửa đổi.

## Virtual Private Gateway (VPG) là gì?
Là một thành phần của Amazon Virtual Private Cloud (VPC) đóng vai trò là điểm đầu mối để kết nối mạng VPC với mạng bên ngoài, như mạng on-premises hoặc các mạng khác qua VPN (Virtual Private Network) hoặc AWS Direct Connect.

Nói cách khác, VPG là gateway do AWS quản lý, được gắn vào VPC để phục vụ cho việc thiết lập các kết nối bảo mật VPN site-to-site hoặc kết nối riêng tư AWS Direct Connect từ mạng bên ngoài vào VPC của bạn.

Tính năng chính của Virtual Private Gateway:
- Hỗ trợ kết nối VPN site-to-site giữa mạng công ty hoặc datacenter với VPC AWS, giúp mở rộng mạng trên đám mây một cách an toàn.
- Cung cấp điểm kết nối cho AWS Direct Connect để truyền dữ liệu tốc độ cao, bảo mật giữa môi trường on-premise và AWS.
- Quản lý và chịu trách nhiệm định tuyến lưu lượng đến và đi từ VPC thông qua VPN hoặc Direct Connect.

Mối quan hệ với các thành phần khác:
- VPG được gắn vào VPC.
- Kết nối với Customer Gateway (CGW), thiết bị đại diện cho mạng bên ngoài để tạo đường hầm VPN.
- VPG kết hợp Route Table trong VPC để điều phối lưu lượng đến/đi điểm kết nối này.

Tóm lại, Virtual Private Gateway là cổng riêng ảo do AWS quản lý dùng để kết nối an toàn giữa mạng VPC trên AWS với các mạng bên ngoài thông qua VPN hoặc Direct Connect.


## phân biệt các dịch vụ Threat Protection & Monitoring 
| Dịch vụ            | Mục đích chính                           | Đối tượng bảo vệ                | Phương pháp hoạt động                                              | Vai trò chính                                  |
|--------------------|-----------------------------------------|--------------------------------|-------------------------------------------------------------------|-----------------------------------------------|
| **AWS Shield**     | Bảo vệ khỏi tấn công DDoS                | Ứng dụng, dịch vụ AWS           | Tự động giảm thiểu các cuộc tấn công DDoS cấp mạng (Layer 3 & 4) | Phòng vệ ngăn chặn tấn công từ chối dịch vụ  |
| **AWS WAF**        | Web Application Firewall                 | Ứng dụng web, API ở Layer 7     | Chặn các cuộc tấn công ứng dụng web phổ biến như SQLi, XSS, bot  | Lọc và bảo vệ lưu lượng HTTP/HTTPS            |
| **Amazon GuardDuty**| Phát hiện mối đe dọa thông minh          | Toàn bộ tài khoản, khối lượng công việc AWS | Dùng machine learning, phân tích nhật ký CloudTrail, VPC Flow Logs, DNS logs để phát hiện hành vi bất thường | Giám sát và cảnh báo các nguy cơ bảo mật      |
| **Amazon Macie**   | Phát hiện và bảo vệ dữ liệu nhạy cảm    | Dữ liệu đặc biệt trên S3        | Sử dụng machine learning và so khớp mẫu để tự động nhận diện dữ liệu nhạy cảm | Bảo vệ dữ liệu quan trọng, hỗ trợ tuân thủ    |
| **AWS Inspector**  | Quét và quản lý lỗ hổng bảo mật          | EC2, container ECR, Lambda      | Quét và đánh giá rủi ro lỗ hổng bảo mật dựa trên CVE, cấu hình sai, tiêu chuẩn bảo mật | Đánh giá và ưu tiên xử lý lỗ hổng bảo mật    |

## Khác biệt AWS Glue và AWS Lake Formation
| Tiêu chí             | AWS Glue                                                                                                 | AWS Lake Formation                                                                        |
|----------------------|---------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------|
| **Chức năng chính**      | Dịch vụ ETL serverless cho phép trích xuất, chuyển đổi, tải dữ liệu (Extract, Transform, Load).          | Dịch vụ quản lý, bảo mật và chính sách truy cập cho data lake (hồ dữ liệu) trên S3.       |
| **Vai trò trong Data Lake** | Thực thi pipeline xử lý dữ liệu, công việc biến đổi, làm sạch, di chuyển dữ liệu giữa nhiều nguồn.       | Thiết lập, quản lý quyền truy cập, bảo vệ dữ liệu, và tổ chức metadata cho data lake.     |
| **Data Catalog**          | Cung cấp Data Catalog dùng chung cho việc xác định schema và quản lý metadata của dữ liệu.               | Sử dụng Data Catalog để gắn quyền truy cập chi tiết và tập trung bảo mật dữ liệu.         |
| **Mục tiêu cuối cùng**     | Chuyển đổi và chuẩn hóa dữ liệu để đưa vào data lake hoặc data warehouse.                                | Quản lý, bảo vệ dữ liệu trong data lake và giúp lưu trữ dữ liệu tuân thủ chính sách bảo mật. |
| **Tính năng bổ sung**      | Tự động tạo mã ETL, hỗ trợ nhiều định dạng dữ liệu và triggers, workflow phức tạp.                      | Kiểm soát truy cập dữ liệu theo bảng, cột, thuộc tính người dùng, tích hợp với các dịch vụ phân tích khác.  |

- AWS Lake Formation tập trung vào quản lý và bảo mật hồ dữ liệu (data lake). Nó giúp bạn thiết lập, phân loại, bảo vệ và kiểm soát quyền truy cập dữ liệu tập trung trong AWS Glue Data Catalog và Amazon S3. Lake Formation là công cụ quản trị dữ liệu theo mô hình data lake, cung cấp khả năng kiểm soát phân quyền chi tiết ở cấp bảng, cột và vị trí lưu trữ dữ liệu.
- AWS Glue là dịch vụ thực thi quy trình ETL (Extract, Transform, Load), giúp thu thập, làm sạch, chuẩn hóa và chuyển đổi dữ liệu từ nhiều nguồn khác nhau trước khi lưu vào data lake hoặc data warehouse. Glue chứa các công cụ như Glue Crawlers để tự động phát hiện và cập nhật metadata, Glue ETL jobs để xử lý dữ liệu.

**Mối quan hệ giữa AWS Lake Formation và Glue**  
Lake Formation sử dụng AWS Glue Data Catalog làm kho lưu trữ metadata trung tâm và sử dụng các công việc ETL của Glue để thực thi các quy trình xử lý dữ liệu trong hồ dữ liệu. Lake Formation cung cấp lớp bảo mật và quản lý truy cập nâng cao cho Glue Data Catalog và dữ liệu trong S3.

Bạn có thể nói Lake Formation là "cha", chịu trách nhiệm quản lý và bảo vệ hồ dữ liệu, còn AWS Glue là "con", đảm nhận xử lý dữ liệu (ETL) và cập nhật metadata trong data lake.  

**Ví dụ minh họa**  
Một công ty xây dựng data lake trên AWS:  
- Dữ liệu nguồn từ các hệ thống on-premise và ứng dụng trực tuyến được thu thập và chuyển sang S3 sử dụng các công việc ETL của AWS Glue để chuẩn hóa dữ liệu.
- Metadata của dữ liệu được lưu trong Glue Data Catalog, do đó hệ thống luôn biết cấu trúc, định dạng dữ liệu.
- AWS Lake Formation được sử dụng để kiểm soát quyền truy cập dữ liệu một cách chi tiết, đảm bảo đúng người được phép truy cập đúng dữ liệu, đồng thời ghi lại lịch sử truy cập để phục vụ compliance.
- Các bộ phận phân tích dữ liệu hoặc máy học truy cập data lake thông qua các dịch vụ tích hợp khác (Athena, Redshift, SageMaker) với quyền truy cập được kiểm soát bởi Lake Formation.

## AWS config
Là dịch vụ quản lý cấu hình tài nguyên trên AWS, giúp bạn ghi lại, theo dõi và đánh giá chi tiết cấu hình của các tài nguyên trong tài khoản AWS theo thời gian. Nó cung cấp lịch sử các thay đổi cấu hình, kiểm tra sự tuân thủ của tài nguyên dựa trên các chính sách đã định nghĩa và giúp phát hiện các thay đổi có thể ảnh hưởng đến bảo mật hoặc vận hành.
- Ghi lại cấu hình và các thay đổi của tài nguyên (ví dụ: EC2, S3, VPC, IAM) theo thời gian.
- Đánh giá sự tuân thủ của tài nguyên dựa trên các quy tắc cấu hình do người dùng hoặc AWS quản lý.
- Hỗ trợ cảnh báo và tự động khắc phục khi phát hiện cấu hình không tuân thủ.
- Tổng hợp thông tin cấu hình đa tài khoản, đa vùng lắp ghép để quản lý tập trung.
- Cho phép truy vấn nâng cao (Advanced Queries) để lấy thông tin chi tiết về các tài nguyên.
- Tích hợp với AWS Organizations, SNS, EventBridge để mở rộng giám sát và cảnh báo.

**Ví dụ Config Rules**  
Ví dụ dưới đây là một mẫu JSON cấu hình cho AWS Managed Rule kiểm tra bắt buộc các EC2 instance phải có tag CostCenter và Owner:
```json
{
  "ConfigRuleName": "RequiredTagsForEC2Instances",
  "Description": "Checks whether the CostCenter and Owner tags are applied to EC2 instances.",
  "Scope": {
    "ComplianceResourceTypes": [
      "AWS::EC2::Instance"
    ]
  },
  "Source": {
    "Owner": "AWS",
    "SourceIdentifier": "REQUIRED_TAGS"
  },
  "InputParameters": "{\"tag1Key\":\"CostCenter\",\"tag2Key\":\"Owner\"}"
}
```

## ECS anywhere là gì?
Amazon ECS Anywhere là một tính năng của Amazon Elastic Container Service (ECS) cho phép bạn dễ dàng chạy và quản lý các ứng dụng container trên cơ sở hạ tầng tại chỗ (on-premises) hoặc các môi trường không phải AWS, bao gồm cả máy chủ vật lý (bare metal) và máy ảo (VM).

**Features**  
- Quản lý container trên hạ tầng tại chỗ hoặc bất kỳ cloud nào sử dụng ECS control plane.
- Tính năng tương tự ECS trên AWS, bao gồm chạy task, service, điều phối container, quản lý trạng thái.
- Hỗ trợ đa nền tảng với các hệ điều hành Linux phổ biến.
- Hoạt động tích hợp với các công cụ CI/CD, bảo mật và quản lý tài nguyên của AWS.
- Tích hợp giám sát và logging tập trung.

**Use Cases** 
- Hiện đại hóa các ứng dụng và chuyển đổi workload on-premises sang container mà không cần thay đổi công cụ vận hành.
- Chạy workload tại vị trí biên (edge location) để giảm độ trễ và tăng hiệu suất.
- Doanh nghiệp có yêu cầu về tuân thủ dữ liệu hoặc bảo mật không thể di chuyển toàn bộ lên đám mây.
- Quản lý tập trung container dù khối lượng công việc được phân bổ tại nhiều vị trí khác nhau.

## AWS App Runner là gì
Là một dịch vụ được quản lý hoàn toàn (fully managed service) do Amazon Web Services cung cấp, giúp triển khai nhanh chóng và dễ dàng các ứng dụng web và API dưới dạng container mà không yêu cầu người dùng phải có kiến thức chuyên sâu về quản lý hạ tầng hoặc container orchestration.

**Concept**  
App Runner cho phép bạn triển khai ứng dụng container trực tiếp từ mã nguồn (GitHub, CodeCommit) hoặc từ container image lưu trữ trên Amazon ECR hoặc public registry. Dịch vụ sẽ tự động thực hiện build (nếu cần), triển khai, cấu hình load balancer, cân bằng tải và tự động mở rộng ứng dụng dựa trên lưu lượng thực tế.

**Features**  
- Triển khai nhanh ứng dụng web và API container mà không cần quản lý server hay orchestrator.
- Hỗ trợ cấu hình CPU, bộ nhớ, kiểm tra trạng thái ứng dụng, chính sách mở rộng tự động.
- Tích hợp load balancing và DNS tên miền public mặc định.
- Định tuyến và bảo mật tích hợp, có thể cấu hình kết nối với VPC.
- Tích hợp giám sát logging, metrics qua CloudWatch.
- Tự động mở rộng dựa trên lưu lượng và số lượng yêu cầu đồng thời.
- Hỗ trợ CI/CD bằng cách kết nối trực tiếp với kho mã nguồn.

**Use Cases**  
- Triển khai nhanh các ứng dụng web hoặc API microservices.
- Phát hành nhanh các phiên bản ứng dụng mới với CI/CD.
- Các ứng dụng cần mở rộng linh hoạt theo lưu lượng mà không muốn lo lắng về quản lý hạ tầng.
- Các microservices độc lập chạy container nhỏ gọn.

Tóm lại, AWS App Runner đơn giản hóa quá trình triển khai và vận hành ứng dụng container trên AWS, giúp developer tập trung vào phát triển ứng dụng thay vì quản lý cơ sở hạ tầng phức tạp.

**Khi nào dùng AWS App Runner và khi nào dùng Amazon ECS Fargate**
| Tiêu chí             | AWS App Runner                                                                                     | Amazon ECS Fargate                                                                               |
|----------------------|--------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------|
| **Mức độ đơn giản**     | Rất đơn giản, dành cho developer muốn deploy nhanh, không cần quản lý hạ tầng, tự động mở rộng, load balancing tích hợp sẵn. | Cần cấu hình chi tiết hơn, yêu cầu setup task definition, cluster, load balancer riêng.        |
| **Trường hợp sử dụng chính** | Ứng dụng web, API nhỏ đến vừa, dùng HTTP request-response đơn giản.                              | Ứng dụng đa dạng hơn như microservices, batch processing, event processing, TCP/UDP,...         |
| **Kiểm soát tài nguyên**    | Giới hạn cấu hình CPU, RAM; ít tùy biến networking, bảo mật.                                  | Tùy chỉnh sâu về CPU, RAM, networking, IAM, security groups, VPC, hơn hẳn App Runner.            |
| **Khả năng mở rộng (scaling)** | Tự động scale dựa trên số request, có thể scale xuống 0 khi không có lưu lượng (giảm chi phí). | Tự động scale dựa trên metric như CPU, network, request; không scale xuống 0 container.         |
| **Chi phí**            | Thường rẻ hơn khi workload nhỏ và có thời gian idle dài.                                         | Chi phí hiệu quả hơn cho workload lớn, đa tác vụ.                                              |
| **Tích hợp CI/CD**       | Kết nối trực tiếp với GitHub, CodeCommit, ECR dễ dàng.                                          | Phức tạp hơn, cần cấu hình pipeline tích hợp với ECS task.                                     |


**Tóm lại**  
- Dùng AWS App Runner khi muốn triển khai nhanh chóng, đơn giản, ứng dụng web/API quy mô nhỏ, ít cần tùy chỉnh phức tạp và có thể tận dụng khả năng scale đến 0, tiết kiệm chi phí khi idle.
- Dùng Amazon ECS Fargate khi cần kiểm soát chi tiết môi trường container, hỗ trợ các loại workload đa dạng hơn, tích hợp sâu với hệ sinh thái AWS, phù hợp cho các ứng dụng doanh nghiệp quy mô lớn, đa tác vụ.

Cả hai đều cung cấp giải pháp serverless container giúp giảm gánh nặng quản lý máy chủ nhưng mức độ tùy chỉnh và khả năng mở rộng linh hoạt của ECS Fargate cao hơn, trong khi App Runner ưu tiên trải nghiệm đơn giản, nhanh gọn hơn.AWS App Runner và Amazon ECS Fargate đều là dịch vụ chạy container serverless giúp giảm thiểu quản lý hạ tầng, nhưng có sự khác biệt quan trọng:

- AWS App Runner hướng đến ứng dụng web/API đơn giản, triển khai nhanh, không cần cấu hình phức tạp. Nó tích hợp sẵn load balancing, tự động mở rộng dựa trên số request, có thể scale xuống 0 khi idle giúp tiết kiệm chi phí cho workload nhẹ, ít traffic.
- Amazon ECS Fargate phù hợp workload đa dạng hơn như microservices, batch, event, với khả năng tùy chỉnh CPU, RAM, cấu hình mạng, IAM, security group chi tiết. ECS Fargate đòi hỏi thiết lập cấu hình task, cluster, service… cho phép kiểm soát sâu hơn nhưng phức tạp hơn.

Tóm lại, chọn App Runner khi cần deploy nhanh, đơn giản cho ứng dụng HTTP request-response nhỏ hoặc vừa. Chọn ECS Fargate khi có yêu cầu phức tạp hơn, cần nhiều tuỳ chỉnh, workload lớn hoặc đa dạng.

## AWS App2Container là gì?
Là một công cụ dòng lệnh do AWS cung cấp, giúp các nhà phát triển hiện đại hóa các ứng dụng hiện có chạy trên máy chủ tại chỗ hoặc máy ảo thành các ứng dụng container, có thể triển khai và quản lý trên các dịch vụ container của AWS như Amazon ECS, Amazon EKS hoặc AWS App Runner.  

**Khái niệm**  
- App2Container giúp chuyển đổi tự động các ứng dụng Java và .NET thành container mà không cần có mã nguồn gốc.
- Công cụ này sẽ phân tích ứng dụng đang chạy trên máy chủ, xác định các phụ thuộc, tạo Dockerfile và image container.
- Tạo ra các tài nguyên AWS cần thiết như CloudFormation template, ECS task definition, hoặc các file cấu hình để triển khai ứng dụng trên nền tảng container AWS.
- Có thể tích hợp pipeline CI/CD tự động để xây dựng và triển khai container.

**Lợi ích**  
- Giảm thiểu công sức, thời gian hiện đại hóa các ứng dụng cũ mà không cần viết lại mã.
- Đơn giản hóa việc chuyển đổi và triển khai ứng dụng sang môi trường container.
- Tận dụng các dịch vụ container AWS với các best practice về bảo mật và mở rộng.


## AWS Batch là gì?
AWS Batch là dịch vụ tính toán theo lô được quản lý hoàn toàn bởi AWS, giúp chạy các công việc batch (xử lý theo lô) container hóa quy mô lớn một cách hiệu quả.

**Concept** 
- AWS Batch tự động lập kế hoạch, điều phối và chạy các công việc containerized như machine learning, tính toán mô phỏng, phân tích dữ liệu trên các môi trường tính toán AWS như Amazon ECS, EKS, hoặc Fargate.
- Tự động cung cấp tài nguyên tính toán, tối ưu phân phối công việc nhằm giảm thiểu chi phí và thời gian xử lý.
- Hỗ trợ các loại tác vụ từ đơn giản đến phức tạp, có thể chạy trên nhiều EC2 hoặc Fargate instances.

**Features** 
- Định nghĩa công việc (job definition) với các tài nguyên CPU, bộ nhớ, IAM roles, biến môi trường, cấu hình container.
- Hỗ trợ job queues với ưu tiên khác nhau giúp phân phối hiệu quả tài nguyên.
- Định nghĩa thứ tự phụ thuộc giữa các công việc.
- Hỗ trợ đa container job, phân phối các container phụ trong một job.
- Hỗ trợ công việc HPC (High Performance Computing) đa node, tích hợp Elastic Fabric Adapter.
- Tự động mở rộng tài nguyên dựa trên nhu cầu công việc.
- Lập kế hoạch chạy job ưu tiên, phân bổ tài nguyên tối ưu.
- Tích hợp với SageMaker Training để quản lý tác vụ machine learning.

**Use Cases**  
- Xử lý batch data lớn, mô phỏng khoa học, phân tích dữ liệu, tính toán kỹ thuật.
- Tác vụ machine learning training theo lô.
- Tự động xử lý các workflow có nhiều bước với sự phụ thuộc.
- Biểu diễn phức tạp của các jobs đa container hay HPC workloads.
- Thay thế các hệ thống batch truyền thống với hạ tầng cloud tự động và dễ mở rộng. 

Tóm lại, AWS Batch tập trung vào đơn giản hóa việc chạy các công việc batch container hóa trên AWS, giúp tự động quản lý tài nguyên, chạy tối ưu và giảm chi phí cho các ứng dụng tính toán quy mô lớn.AWS Batch là dịch vụ tính toán theo lô được quản lý hoàn toàn trên AWS, giúp lập kế hoạch, điều phối và chạy các tác vụ batch container hóa quy mô lớn như máy học, mô phỏng và phân tích dữ liệu trên các môi trường EC2, Fargate hoặc EKS.

## CloudWatch là gì?
- Thu thập số liệu (metrics) và nhật ký (logs) từ các dịch vụ AWS như EC2, RDS, Lambda, S3, Elasticsearch, và cả các ứng dụng tùy chỉnh.
- Hỗ trợ giám sát real-time, cung cấp các biểu đồ, cảnh báo, dashboard để phát hiện sự cố và tối ưu vận hành.
- Giúp hiểu rõ trạng thái hoạt động, sử dụng tài nguyên và hiệu năng ứng dụng.

**Features**  
- Metrics và Logs: Thu thập dữ liệu theo thời gian thực, hỗ trợ metric mặc định và custom metrics, lưu trữ số liệu tối đa 15 tháng.
- Cảnh báo (Alarms): Tạo các cảnh báo dựa trên ngưỡng metric, tự động gửi thông báo qua SNS, hoặc kích hoạt các hành động tự động như auto scaling.
- Dashboard: Tạo dashboard tùy chỉnh để theo dõi số liệu tổng hợp của nhiều tài nguyên, ứng dụng.
- Events và Rules: Tự động phản hồi theo các sự kiện hệ thống, kết hợp với AWS Lambda thực hiện các hành động tự động.
- Insights & Anomaly Detection: Phân tích và phát hiện bất thường trong dữ liệu để cảnh báo sớm.
    - Là tính năng dùng các thuật toán machine learning để phân tích dữ liệu số liệu (metrics) theo thời gian.
    - Tự động học các mẫu hành vi bình thường của hệ thống, ví dụ lưu lượng truy cập, CPU sử dụng, hoặc độ trễ ứng dụng.
    - Phát hiện sớm các điểm bất thường so với mô hình hành vi bình thường, ví dụ đột ngột tăng hoặc giảm CPU, lưu lượng mạng bất thường.
    - Có thể tạo cảnh báo tự động dựa trên những phát hiện này, giúp phát hiện lỗi hoặc sự cố nhanh hơn so với ngưỡng cố định truyền thống.
    
    **Ví dụ:**  
    Một ứng dụng web có lưu lượng truy cập trung bình trong giờ cao điểm là 1000 request/giây, nhưng đột ngột giảm xuống chỉ còn 100 request/giây trong 10 phút. Anomaly Detection sẽ phát hiện đây là sự bất thường so với mô hình bình thường và tạo cảnh báo cho đội ngũ vận hành nhanh chóng điều tra nguyên nhân.
- Logs Insights: Công cụ phân tích log mạnh mẽ, hỗ trợ truy vấn và tổng hợp dữ liệu log.
    - Là công cụ phân tích nhật ký log theo cú pháp truy vấn tương tự SQL.
    - Cho phép lọc, tổng hợp, phân loại và trực quan dữ liệu log rất lớn từ máy chủ, ứng dụng.
    - Giúp nhanh chóng tìm ra lỗi, pattern, hoặc khảo sát chi tiết về hoạt động hệ thống dựa trên các trường dữ liệu log.
    - Tích hợp giao diện làm việc trực quan trên Console, khả năng tạo dashboard từ kết quả truy vấn.

    **Ví dụ:**  
    Bạn có thể truy vấn log để đếm số lần xuất hiện lỗi "TimeoutException" trong 1 giờ gần nhất, hoặc nhóm các log theo mã lỗi, IP client để phát hiện pattern gây lỗi hệ thống.
- Tích hợp sâu với AWS: Liên kết với hơn 70 dịch vụ AWS giúp giám sát toàn diện và quản lý tự động.

## AWS X-Ray là gì?
Là một dịch vụ của Amazon giúp thu thập và phân tích dữ liệu về các yêu cầu mà ứng dụng của bạn phục vụ. Nó cho phép bạn xem chi tiết lộ trình một yêu cầu đi qua các thành phần khác nhau của ứng dụng, từ thành phần front-end, các microservices đến các cơ sở dữ liệu, API, và các tài nguyên khác, giúp phát hiện nguyên nhân gốc rễ của sự cố và cải thiện hiệu suất ứng dụng.
- Phân tích và gỡ lỗi ứng dụng phân tán: X-Ray giúp theo dõi luồng request và response của ứng dụng, ngay cả khi ứng dụng được xây dựng trên kiến trúc microservices, các thành phần phân tán chạy trên nhiều instance, container hoặc serverless.
- Trace Map: Tạo bản đồ dịch vụ hiển thị các thành phần ứng dụng và phụ thuộc của chúng, với các thông tin về số lượng yêu cầu, độ trễ, tỷ lệ lỗi.
- Root Cause Analysis: Giúp tìm ra điểm nghẽn, các lỗi tiềm ẩn gây trễ hoặc ngừng hoạt động trong ứng dụng.
- Tích hợp sâu với AWS: Hỗ trợ thu thập trace từ EC2, ECS, Lambda, Elastic Beanstalk, API Gateway và nhiều dịch vụ AWS khác.

## AWS CloudTrail là gì?
- CloudTrail ghi lại lịch sử chi tiết mọi hành động gọi API (thực hiện qua Console, SDK, CLI) của người dùng, vai trò, hoặc dịch vụ AWS.
- Các hoạt động này được gọi là sự kiện (events) và bao gồm cả những thay đổi cấu hình tài nguyên, tạo/xóa tài nguyên, truy cập dịch vụ...
- CloudTrail lưu lại các sự kiện trong các bản ghi (log files) có thể lưu trữ lâu dài trong Amazon S3 hoặc phân tích với Amazon Athena.

**Features**  
- Ghi nhật ký tự động trên phạm vi toàn bộ vùng (multi-region) và tài khoản AWS.
- Phân biệt các loại sự kiện: Management Events (quản lý tài nguyên), Data Events (điều chỉnh dữ liệu granular như đọc ghi S3, Lambda).
- Hỗ trợ CloudTrail Insights - phát hiện hoạt động bất thường kiểu truy cập API lạ hay tấn công bảo mật.
- Tích hợp với AWS CloudWatch, EventBridge để chủ động cảnh báo, phản hồi tự động.
- Hỗ trợ tuân thủ các chuẩn như PCI, HIPAA, SOC với nhật ký bất biến và báo cáo audit.

**Use Cases**  
- Kiểm tra ai, khi nào, làm gì trên tài khoản AWS.
- Điều tra sự cố, phân tích nguyên nhân gốc rễ các thay đổi hoặc lỗi.
- Giám sát bảo mật, phát hiện truy cập không hợp lệ hoặc hành vi bất thường.
- Hỗ trợ audit, tuân thủ quy định nội bộ và bên ngoài.
- Theo dõi hoạt động mạng, API và dữ liệu cho các tài nguyên AWS quan trọng.


## IP address-type target group là gì?
IP address-type target group giúp load balancer AWS có thể chuyển tiếp traffic đến các địa chỉ IP cụ thể, mở rộng phạm vi sử dụng beyond EC2 instances, giúp triển khai các kiến trúc đa tầng, microservices hoặc hybrid infrastructure hiệu quả hơn.


## Amazon Route 53 là gì?
Amazon Route 53 là dịch vụ web DNS (Domain Name System) có tính sẵn sàng cao và khả năng mở rộng lớn của AWS, giúp quản lý và định tuyến lưu lượng truy cập internet đến các ứng dụng hoạt động trên AWS hoặc bên ngoài.

**Concept**  
- Route 53 dịch tên miền thân thiện người dùng (ví dụ example.com) thành địa chỉ IP (ví dụ 192.0.2.1) để các máy tính có thể kết nối với nhau.
- Ngoài dịch vụ DNS, Route 53 còn cung cấp đăng ký tên miền, kiểm tra sức khỏe endpoint, và khả năng định tuyến lưu lượng thông minh.

**Features**  
- Domain Registration: Cho phép đăng ký, chuyển và quản lý tên miền.
- DNS Routing: Quản lý các bản ghi DNS theo nhiều kiểu (A, AAAA, CNAME, TXT, MX, NS,...).
    - A (Address Record): Ánh xạ tên miền đến địa chỉ IPv4. Ví dụ: www.example.com → 192.0.2.1.
    - AAAA (IPv6 Address Record): Ánh xạ tên miền đến địa chỉ IPv6. Ví dụ: www.example.com → 2001:0db8::1.
    - CNAME (Canonical Name Record): Bản ghi bí danh, ánh xạ một tên miền tới một tên miền khác. Ví dụ: blog.example.com → example.com. Không được dùng cho tên miền gốc (zone apex).
    - Alias record: giúp trỏ một tên miền hoặc tên miền con (domain/subdomain) tới một tài nguyên AWS mà không cần sử dụng địa chỉ IP hoặc tên miền truyền thống, ví dụ như CloudFront distribution, Elastic Load Balancer, S3 bucket tĩnh website, hoặc các tài nguyên AWS khác.
    - MX (Mail Exchange Record): Xác định mail server nhận email cho tên miền. Bao gồm độ ưu tiên và tên máy chủ email. Ví dụ: example.com MX 10 mail.example.com.
    - NS (Name Server Record): Xác định máy chủ DNS chịu trách nhiệm cho vùng (zone) DNS cụ thể.
    - TXT (Text Record): Lưu trữ dữ liệu dạng văn bản, phục vụ nhiều mục đích như xác thực domain (SPF, DKIM), hoặc các thông tin tùy chỉnh.
    - SPF (Sender Policy Framework): Một dạng bản ghi TXT dùng để xác định những máy chủ được phép gửi email thay mặt cho domain.
    - SRV (Service Locator): Định nghĩa dịch vụ cụ thể ở location và cổng dịch vụ.
- Health Checks: Theo dõi trạng thái của các endpoint như web server, tự động chuyển hướng lưu lượng khỏi các endpoint không khỏe mạnh.
- Routing Policies: Hỗ trợ đa dạng chính sách định tuyến như Simple, Weighted, Latency-based, Failover, Geolocation, Geoproximity để tối ưu hiệu suất và độ khả dụng.
    - Simple Routing: Trả về một hoặc nhiều địa chỉ IP mà không có sự phân phối nâng cao, thích hợp cho các trường hợp đơn giản.
    - Weighted Routing: Phân phối lưu lượng dựa trên trọng số do người dùng thiết lập. Ví dụ gửi 70% traffic đến server A và 30% đến server B để thử nghiệm A/B hoặc cân bằng tải.
    - Latency-based Routing: Route 53 trả về endpoint có độ trễ thấp nhất tới người dùng dựa trên các phép đo độ trễ mạng.
    - Failover Routing: Tự động chuyển hướng traffic sang bản sao dự phòng khi endpoint chính gặp sự cố, tăng độ khả dụng.
    - Geolocation Routing: Phân phối lưu lượng dựa trên vị trí địa lý của người dùng (quốc gia hoặc khu vực) giúp phục vụ nội dung theo vùng miền.
    - Geoproximity Routing (with Traffic Bias): Tương tự Geolocation nhưng cho phép điều chỉnh vùng phục vụ bằng cách ưu tiên/giảm ưu tiên lưu lượng theo khoảng cách địa lý.
    - Multi-value Answer Routing: Trả về nhiều câu trả lời DNS (ví dụ nhiều địa chỉ IP), cho phép Route 53 kiểm tra trạng thái sức khỏe của các endpoint và loại bỏ các endpoint không khỏe.
- DNS Query Logging: Ghi log và theo dõi các truy vấn DNS để phân tích, bảo mật.
- Private DNS: Hỗ trợ định tuyến DNS riêng trong Amazon VPC.
- DNS Failover: Chuyển hướng lưu lượng tự động khi phát hiện lỗi.
- Integration with AWS services: Tích hợp sâu với CloudFront, S3, ELB, EC2…

## AWS AppSync là gì?
AWS AppSync là dịch vụ quản lý API GraphQL do Amazon Web Services cung cấp, giúp các nhà phát triển xây dựng các ứng dụng web và di động với khả năng truy vấn, cập nhật dữ liệu từ nhiều nguồn khác nhau một cách dễ dàng và hiệu quả.
- GraphQL API là một ngôn ngữ truy vấn và thao tác dữ liệu nguồn mở dành cho API, cho phép client (ứng dụng phía người dùng) yêu cầu chính xác dữ liệu họ cần từ server mà không nhận thêm bất kỳ dữ liệu thừa nào. GraphQL giúp giảm việc lấy thừa hoặc thiếu dữ liệu thường gặp ở các API truyền thống như REST.  

    **Ví dụ về REST API bị lấy thừa dữ liệu (Over-fetching)**  
    Giả sử có API REST trả về thông tin user với endpoint:
    ```text
    GET /users/123
    ```
    Server trả về toàn bộ thông tin user:
    ```json
    {
        "id": 123,
        "name": "Nguyen Van A",
        "email": "a@example.com",
        "address": "123 Đường ABC",
        "phone": "0123456789",
        "followers": 1000,
        "posts": [ /* danh sách bài viết */ ]
    }
    ```
    Client chỉ cần lấy tên và email nhưng phải nhận toàn bộ dữ liệu, dẫn đến dữ liệu thừa tải không cần thiết.  

    **Ví dụ về REST API bị lấy thiếu dữ liệu (Under-fetching)**  
    Giả sử client cần lấy thông tin user cùng danh sách các bình luận; với REST API, client phải gọi nhiều endpoint:
    ```text
    GET /users/123
    GET /users/123/comments
    ```
    Điều này dẫn đến nhiều request và độ trễ, phức tạp khi phải tổng hợp lại dữ liệu.

    **Cách GraphQL API giải quyết thừa thiếu dữ liệu**  
    Client có thể gửi truy vấn thông minh yêu cầu chính xác các trường dữ liệu cần như:  
    ```GraphQL
    query {
        user(id: 123) {
            name
            email
            comments {
            id
            content
            }
        }
    }
    ```
    Server chỉ trả về đúng phần dữ liệu client cần:
    ```GraphQL
    {
        "data": {
            "user": {
            "name": "Nguyen Van A",
            "email": "a@example.com",
            "comments": [
                {"id": "c1", "content": "Bình luận 1"},
                {"id": "c2", "content": "Bình luận 2"}
            ]
            }
        }
    }
    ```

**Feature**  
- GraphQL API: Cung cấp một API GraphQL để truy vấn (Query), cập nhật (Mutation) và đăng ký (Subscription) dữ liệu.
- Realtime Data: Hỗ trợ cập nhật dữ liệu thời gian thực qua WebSocket, rất phù hợp cho các ứng dụng cần đồng bộ tức thì như chat, dashboard.
- Tích hợp đa nguồn dữ liệu: Kết nối với nhiều nguồn dữ liệu như DynamoDB, RDS, Lambda, Elasticsearch, API REST,...
- Quản lý backend: AWS tự quản lý backend, giúp nhà phát triển không phải lo về vận hành server.
- Bảo mật: Hỗ trợ nhiều phương thức xác thực và ủy quyền như API Keys, IAM, Cognito, OpenID Connect.
- Hỗ trợ offline: Cho phép ứng dụng hoạt động ngoại tuyến và đồng bộ dữ liệu khi có kết nối trở lại.
- Tính năng caching: Cải thiện hiệu suất truy vấn và giảm tải nguồn dữ liệu.

**Use case**  
- Phát triển ứng dụng realtime như chat, thông báo.
- Ứng dụng mobile/web cần đồng bộ dữ liệu thời gian thực.
- Hệ thống dashboard, phân tích dữ liệu cập nhật liên tục.

Tóm lại, AWS AppSync là dịch vụ serverless giúp xây dựng API GraphQL nhanh chóng, dễ dàng, có khả năng mở rộng và hỗ trợ realtime, giảm bớt gánh nặng quản lý backend cho nhà phát triển.



## Amazon API Gateway là gì?
Là dịch vụ do AWS quản lý hoàn toàn, cung cấp chức năng tạo, quản lý, giám sát và bảo vệ các API (giao diện lập trình ứng dụng) ở mọi quy mô. API Gateway đóng vai trò như cổng "cửa trước" giúp các ứng dụng hoặc client truy cập vào dữ liệu, logic nghiệp vụ và các dịch vụ backend một cách an toàn và hiệu quả.
- API Gateway hoạt động như một reverse proxy nâng cao, nhận yêu cầu API từ client, xử lý các tác vụ như xác thực, phân tích, điều hướng và giới hạn lưu lượng, rồi chuyển tiếp đến các dịch vụ backend như AWS Lambda, Elastic Beanstalk, EC2 hoặc HTTP endpoints bên ngoài.
- Cung cấp các tính năng bảo mật, quản lý truy cập và báo cáo phân tích giúp tối ưu trải nghiệm và đảm bảo an toàn cho API.

**Features**  
- Hỗ trợ API RESTful và WebSocket.
- Quản lý lưu lượng truy cập với các tính năng giới hạn tốc độ (throttling) và cache kết quả API để giảm tải backend.
- Xác thực và ủy quyền API với các cơ chế như IAM, Cognito, Lambda authorizer, hoặc khóa API.
- Chuyển đổi, xác thực và kiểm tra dữ liệu đầu vào, đầu ra.
- Quản lý vòng đời API, hỗ trợ phiên bản và các giai đoạn phát hành khác nhau (alpha, beta, production).
- Tạo SDK cho nhiều nền tảng giúp nhà phát triển tích hợp nhanh API.
- Giám sát và thu thập log, theo dõi chỉ số hoạt động API thông qua tích hợp CloudWatch.
- Phục hồi lưu lượng cao và khả năng mở rộng tự động.

**Use Cases**  
- Xây dựng API gateway trung gian cho kiến trúc microservices.
- Cung cấp API cho ứng dụng web và mobile với khả năng quản lý, bảo mật và giám sát tập trung.
- Tạo API thời gian thực cho ứng dụng trò chuyện, bảng điều khiển qua WebSocket.
- Kiểm soát và giới hạn lưu lượng API để phòng chống tấn công hoặc quá tải hệ thống.
- Triển khai các API cho backend serverless sử dụng Lambda.
- Quản lý và phân phối API cho các nhà phát triển bên thứ ba.


## Amazon SageMaker là gì?
Cung cấp giúp các nhà phát triển và nhà khoa học dữ liệu xây dựng, huấn luyện, triển khai và quản lý mô hình machine learning (ML) một cách dễ dàng và hiệu quả trên quy mô lớn mà không cần quản lý hạ tầng phức tạp.

**Features**  
- Data Preparation: Công cụ xử lý dữ liệu (SageMaker Data Wrangler), lưu trữ và quản lý features (Feature Store).
- Model Building: Notebook Jupyter tích hợp, thư viện mẫu, hỗ trợ framework phổ biến (TensorFlow, PyTorch, Scikit-learn...), và các mô hình nền tảng (foundation models).
- Training: Huấn luyện mô hình tự động hoặc tùy chỉnh với hạ tầng phân tán, hỗ trợ GPU, tối ưu chi phí.
- Deployment: Triển khai mô hình đa dạng: real-time inference, batch inference, serverless inference, hỗ trợ autoscaling.
- MLOps & Governance: Công cụ quản lý phiên bản mô hình, kiểm soát truy cập, phát hiện bias, giám sát hiệu suất mô hình.
- Integrations: Kết nối với dịch vụ AWS khác như S3, Lambda, CloudWatch, Athena, Glue, Redshift để phân tích và xử lý dữ liệu.

## AWS Data Exchange là gì?
Cho phép người dùng AWS dễ dàng tìm kiếm, đăng ký (subscribe) và sử dụng dữ liệu từ bên thứ ba trong môi trường đám mây AWS một cách an toàn và hiệu quả.
- Data Exchange cung cấp một marketplace tập trung các bộ dữ liệu, dữ liệu dạng bảng, dữ liệu dịch vụ API từ nhiều nhà cung cấp dữ liệu thuộc các ngành khác nhau như tài chính, y tế, địa lý, tiêu dùng, truyền thông.
- Người dùng có thể đăng ký các dữ liệu này một cách nhanh chóng và trực tiếp sử dụng trên các dịch vụ AWS như Amazon S3, Athena, Redshift, SageMaker.
- Dữ liệu được tổ chức theo cấu trúc gồm Product (sản phẩm dữ liệu), Dataset (bộ dữ liệu), Revisions (phiên bản cập nhật dữ liệu) và Assets (file hoặc API dữ liệu).
- Dịch vụ xử lý việc lưu trữ, bảo mật, phân phối, quản lý đăng ký và thanh toán một cách tập trung và tự động.

**Features**  
- Kho dữ liệu đa dạng với hơn 3,000 sản phẩm dữ liệu từ hơn 250 nhà cung cấp.
- Bao gồm cả dữ liệu thương mại và dữ liệu miễn phí, mở từ các tổ chức chính phủ, học thuật, doanh nghiệp.
- Đăng ký và quản lý các gói dữ liệu trong một giao diện hoặc qua API, SDK.
- Hỗ trợ tùy chỉnh các điều khoản cung cấp dữ liệu cho từng khách hàng cụ thể.
- Tự động cập nhật phiên bản mới nhất của dữ liệu đăng ký.
- Tích hợp sâu với nhiều dịch vụ AWS để dễ dàng phân tích và xử lý dữ liệu.
- Bảo mật dữ liệu với mã hóa dữ liệu khi truyền và lưu trữ.
- Kết hợp hệ thống thanh toán và hóa đơn chung với tài khoản AWS.

**Use Cases**  
- Doanh nghiệp muốn sử dụng dữ liệu bên ngoài để làm giàu cho dữ liệu nội bộ, phục vụ phân tích, machine learning.
- Nhà phát triển dữ liệu muốn công bố và bán dữ liệu của mình tới cộng đồng AWS rộng lớn.
- Tổ chức cần tích hợp và khai thác dữ liệu cập nhật liên tục từ các bên cung cấp.
- Phân tích thị trường tài chính, y tế, dữ liệu địa lý với dữ liệu có sẵn trên nền tảng AWS.
- Tận dụng các dịch vụ AWS để phân tích, xây dựng báo cáo và mô hình dự báo từ dữ liệu của bên thứ ba.

## AWS Compute Optimizer là gì?
Giúp tối ưu hóa tài nguyên tính toán (compute resources) bằng cách phân tích mức sử dụng và cấu hình hiện tại, sau đó đưa ra các khuyến nghị điều chỉnh phù hợp để giảm chi phí và cải thiện hiệu suất.
- Dịch vụ sử dụng thuật toán machine learning phân tích dữ liệu lịch sử sử dụng CPU, bộ nhớ, I/O, băng thông,... của các tài nguyên như EC2, EBS, Lambda, Auto Scaling Groups, RDS.
- Dựa trên phân tích, Compute Optimizer cung cấp khuyến nghị cụ thể về việc tăng hay giảm kích cỡ instance, thay đổi loại instance, tối ưu cấu hình để phù hợp nhất với workload hiện tại.  

**Use cases**  
- Phân tích và điều chỉnh kích cỡ các instance EC2 để tiết kiệm chi phí vận hành.
- Tối ưu hóa lambda function hay auto scaling groups theo workload thực tế.
- Giám sát và tối ưu hóa cấu hình lưu trữ EBS.
- Hỗ trợ các công ty muốn kiểm soát chi phí và hiệu suất trên đám mây AWS một cách chủ động.

## AWS Trusted Advisor là gì?
AWS Trusted Advisor là dịch vụ AWS giúp tối ưu hóa chi phí, cải thiện hiệu suất, tăng cường bảo mật và khả năng phục hồi hệ thống, đồng thời giúp vận hành hiệu quả ở quy mô lớn trên đám mây. Trusted Advisor liên tục đánh giá môi trường AWS của bạn bằng các kiểm tra dựa trên các phương pháp tốt nhất của AWS, thuộc 5 nhóm chính:
- Tối ưu hóa chi phí ([Cost Optimization](./ExerciseAws.md#aws-compute-optimizer-là-gì)): Giúp phát hiện tài nguyên không sử dụng hoặc dư thừa, đề xuất cách giảm chi phí.
- Hiệu suất (Performance): Gợi ý cải thiện hiệu năng của dịch vụ và ứng dụng.
- Bảo mật (Security): Phát hiện cấu hình không an toàn, lỗ hổng bảo mật tiềm ẩn.
- Khả năng chịu lỗi (Fault Tolerance): Đề xuất tăng cường khả năng phục hồi trong trường hợp lỗi hoặc sự cố.
- Giới hạn dịch vụ (Service Limits): Theo dõi và cảnh báo khi tài nguyên gần đạt giới hạn AWS đặt ra.

## Các loại instance EC2 theo phương thức thanh toán (purchase options) phổ biến bao gồm:
| Loại Instance            | Đặc điểm chính                                                      | Khi sử dụng phù hợp                                | Ưu điểm                                 | Nhược điểm                               |
|-------------------------|--------------------------------------------------------------------|--------------------------------------------------|-----------------------------------------|------------------------------------------|
| **On-Demand Instances**  | Thanh toán theo giờ hoặc giây, không cam kết lâu dài               | Workload thay đổi thất thường, cần linh hoạt     | Linh hoạt, không cần trả trước           | Giá cao nhất so với các loại khác        |
| **Reserved Instances**   | Đặt trước trong 1-3 năm, giảm giá lớn (lên đến 72%)               | Workload ổn định, dài hạn                         | Giảm chi phí đáng kể                    | Phải cam kết lâu dài, ít linh hoạt        |
| **Convertible Reserved Instances** | Giống Reserved nhưng có thể thay đổi loại instance trong phạm vi nhóm | Muốn giữ giá giảm nhưng cần linh hoạt cấu hình | Linh hoạt hơn Reserved thường          | Giá cao hơn Reserved tiêu chuẩn          |
| **Scheduled Reserved Instances** | Đặt trước tài nguyên chạy trong khoảng thời gian cố định trong ngày hoặc tuần | Công việc chạy theo lịch cố định                  | Tiết kiệm chi phí khi chạy theo lịch   | Giới hạn về thời gian sử dụng            |
| **Spot Instances**       | Dùng tài nguyên dư thừa AWS với giá giảm tới 90%, có thể bị thu hồi bất cứ lúc nào | Batch job, workload không cần uptime liên tục   | Giá rẻ nhất, tiết kiệm nhiều             | Rủi ro bị thu hồi khi nhu cầu tăng cao   |
| **Dedicated Hosts**      | Thuê máy chủ vật lý riêng                                        | Tuân thủ bản quyền, yêu cầu phần cứng riêng      | Kiểm soát phần cứng, tuân thủ quy định | Chi phí cao, quản lý phức tạp            |
| **Dedicated Instances**  | Instance trên phần cứng riêng, không chia sẻ với khách khác       | Yêu cầu bảo mật cao nhưng không cần máy chủ riêng | Tăng cường bảo mật                      | Giá cao, linh hoạt thấp                   |


## Hibernate instance là gì?
Là một tính năng của Amazon EC2 cho phép tạm dừng hoạt động của một instance bằng cách lưu trạng thái của bộ nhớ RAM (memory) lên ổ đĩa cứng (EBS root volume). Khi instance được "hibernate", nội dung trong RAM được ghi lại để khi khởi động lại instance, nó có thể tiếp tục hoạt động ngay từ trạng thái trước đó, không cần phải khởi động lại từ đầu.

**So sánh trạng thái Stop, Hibernate và Terminate của Amazon EC2 instance**  
| Trạng thái          | Mô tả                                                        | Ảnh hưởng đến dữ liệu lưu trữ                         | Tiền phí                                       | Khởi động lại instance              | Lưu ý đặc biệt                                   |
|---------------------|-------------------------------------------------------------|-------------------------------------------------------|------------------------------------------------|------------------------------------|-------------------------------------------------|
| **Stop Instance**    | Tắt máy ảo, giải phóng CPU và RAM, giữ dữ liệu trên ổ EBS  | Dữ liệu trên ổ EBS giữ nguyên; dữ liệu trên ổ cục bộ mất | Không tính phí CPU, RAM; vẫn tính phí lưu trữ EBS | Có thể bật lại, chạy trên máy chủ mới | Địa chỉ IP public mới được cấp lại khi start lại |
| **Hibernate Instance** | Dừng máy và lưu trạng thái RAM lên ổ EBS                   | RAM được lưu trên EBS, dữ liệu RAM còn nguyên; dữ liệu ổ cục bộ mất | Chỉ tính phí lưu trữ EBS                        | Khởi động nhanh, tiếp tục từ trạng thái trước | Chỉ chạy trên instance EBS, RAM < 150GB           |
| **Terminate Instance** | Xóa vĩnh viễn instance, giải phóng tất cả tài nguyên        | Dữ liệu trên ổ EBS và ổ cục bộ (instance store) bị xóa sạch | Không còn tính phí vì instance bị xóa hoàn toàn | Không thể bật lại, instance mất vĩnh viễn | Không thể khôi phục instance sau terminate       |


## AWS License Manager là gì?
Là dịch vụ giúp quản lý các giấy phép phần mềm (software licenses) từ các nhà cung cấp như Microsoft, SAP, Oracle, IBM một cách tập trung và dễ dàng trên cả môi trường AWS và tại chỗ (on-premises). Dịch vụ này cung cấp khả năng kiểm soát và giám sát việc sử dụng giấy phép, giúp tránh việc vượt hạn mức sử dụng (overages) và giảm rủi ro vi phạm bản quyền hay không tuân thủ quy định.

**Feature**  
- Quản lý tập trung số lượng giấy phép và theo dõi việc sử dụng của giấy phép trên nhiều tài khoản, vùng và môi trường.
- Thiết lập quy tắc kiểm soát việc sử dụng giấy phép, bao gồm giới hạn cứng (hard limits) và mềm (soft limits) khi triển khai tài nguyên mới.
- Hỗ trợ nhiều mô hình giấy phép: giấy phép trọn đời, nổi, thuê bao, và dựa trên số lượng sử dụng.
- Cho phép phát hành, kích hoạt và quản lý giấy phép cấp cho người dùng cuối hoặc tài khoản AWS.
- Tích hợp với các dịch vụ AWS như AWS Organizations, AWS Systems Manager, AWS Marketplace và AWS CloudWatch để theo dõi và báo cáo.
- Hỗ trợ chính sách BYOL (Bring Your Own License) giúp tận dụng giấy phép phần mềm hiện có của doanh nghiệp trên môi trường AWS.
- Dashboards trực quan giúp giám sát việc sử dụng và hỗ trợ kiểm tra audit với các nhà cung cấp phần mềm.
**Lợi ích:**  
- Giảm chi phí bằng cách quản lý hiệu quả giấy phép, tránh mua thừa hoặc vi phạm bản quyền.
- Tăng cường tuân thủ pháp lý và kiểm soát truy cập phần mềm tốt hơn.
- Dễ dàng quản lý giấy phép đa môi trường (đám mây và on-premises).
- Hỗ trợ doanh nghiệp trong việc báo cáo và đối phó với các cuộc kiểm tra phần mềm của nhà cung cấp.8

## AWS Database Migration Service (DMS) là gì?
AWS Database Migration Service (DMS) là dịch vụ do AWS cung cấp giúp di chuyển cơ sở dữ liệu một cách nhanh chóng, an toàn và có độ tin cậy cao, trong đó cơ sở dữ liệu nguồn vẫn hoạt động bình thường trong suốt quá trình di chuyển. DMS có thể di chuyển dữ liệu giữa các cơ sở dữ liệu cùng loại (homogeneous) hoặc khác loại (heterogeneous), ví dụ từ Oracle sang MySQL hoặc từ SQL Server sang Amazon Aurora.

**Feature**  
- Hỗ trợ di chuyển cơ sở dữ liệu đồng nhất (cùng engine) và không đồng nhất (khác engine).
- Duy trì cơ sở dữ liệu nguồn hoạt động liên tục, giảm thiểu thời gian downtime trong quá trình di chuyển.
- Hỗ trợ nhiều hệ quản trị cơ sở dữ liệu phổ biến như Oracle, MySQL, PostgreSQL, SQL Server, MariaDB, MongoDB,...
- Cho phép sao chép dữ liệu liên tục theo thời gian thực, đồng bộ thay đổi dữ liệu giữa nguồn và đích.
- Có thể sử dụng để xây dựng kho dữ liệu, sao lưu dữ liệu, hoặc di chuyển dữ liệu giữa các tài khoản AWS hoặc khu vực khác nhau.
- Quản lý quá trình di chuyển qua các tác vụ replication instance và replication task, với các tùy chỉnh về chuyển đổi dữ liệu.

**Use case**  
- Di chuyển cơ sở dữ liệu từ on-premises lên AWS hoặc giữa các dịch vụ cơ sở dữ liệu trên AWS (ví dụ từ RDS sang Aurora).
- Hiện đại hóa hệ thống, chuyển đổi cơ sở dữ liệu sang nền tảng mới với chi phí thấp.
- Xây dựng hồ dữ liệu tích hợp đa nguồn dữ liệu.
- Tạo bản sao dự phòng hoặc phục hồi dữ liệu theo thời gian thực.

Tóm lại, AWS Database Migration Service giúp doanh nghiệp và nhà phát triển dễ dàng di chuyển và đồng bộ cơ sở dữ liệu đa dạng một cách hiệu quả, giảm thiểu thời gian gián đoạn và chi phí vận hành.

## AWS Schema Conversion Tool (SCT) là gì?
AWS Schema Conversion Tool (AWS SCT) là công cụ giúp tự động chuyển đổi cấu trúc cơ sở dữ liệu (schema) và phần lớn mã nguồn cơ sở dữ liệu, bao gồm bảng, chỉ mục, views, stored procedures, functions, từ hệ quản trị cơ sở dữ liệu nguồn sang định dạng tương thích với hệ quản trị đích trên AWS, như Amazon RDS, Amazon Aurora hoặc Amazon Redshift.

**Feature**  
- Chuyển đổi schema tự động: Chuyển đổi toàn bộ cấu trúc cơ sở dữ liệu, các đối tượng như bảng, chỉ mục, view, trigger, thủ tục lưu trữ.
- Hỗ trợ nhiều loại cơ sở dữ liệu: Hỗ trợ di chuyển dữ liệu giữa các loại database khác nhau (heterogeneous) như từ Oracle, SQL Server sang MySQL, PostgreSQL, Aurora hoặc Redshift.
- Báo cáo đánh giá: Tạo báo cáo chi tiết về mức độ tương thích, các vấn đề cần chỉnh sửa thủ công giúp chuẩn bị kế hoạch di chuyển.
- Quy tắc tùy chỉnh: Cho phép tạo các quy tắc tùy chỉnh để điều chỉnh quá trình chuyển đổi, ví dụ đổi tên cột, thay đổi kiểu dữ liệu.
- Chuyển đổi mã SQL/phân tích: Tự động chuyển đổi ngôn ngữ mã thủ tục, trigger,... sang ngôn ngữ tương thích với hệ đích.
- Giao diện trực quan: Hỗ trợ giao diện đồ họa giúp phân tích schema, thực hiện chuyển đổi dễ dàng hơn.
- Tích hợp với AWS DMS: Sau khi chuyển đổi schema, AWS DMS thực hiện di chuyển dữ liệu, giúp chuyển dữ liệu nhanh, an toàn, và ít gián đoạn.

**Use Case**  
- Di chuyển database truyền thống on-premises lên AWS cloud.
- Chuyển đổi giữa các hệ quản trị cơ sở dữ liệu khác nhau.
- Modern hóa hệ thống, giảm phụ thuộc vào các hệ quản trị thương mại đắt tiền bằng cách chuyển sang cơ sở dữ liệu mã nguồn mở trên AWS.

## Khác nhau  giữa AWS Schema Conversion Tool (SCT) và AWS Database Migration Service (DMS)
| Tiêu chí                  | AWS Schema Conversion Tool (SCT)                                    | AWS Database Migration Service (DMS)                        |
|--------------------------|--------------------------------------------------------------------|-------------------------------------------------------------|
| **Mục đích chính**         | Chuyển đổi schema (cấu trúc database, thủ tục, trigger) giữa các hệ quản trị khác nhau (heterogeneous) | Chuyển dữ liệu giữa các database, đồng bộ dữ liệu thời gian thực |
| **Khi dùng**              | Khi cần chuyển đổi schema giữa các hệ quản trị database khác nhau (ví dụ Oracle sang PostgreSQL) hoặc chuyển đổi phức tạp như data warehouse | Khi chỉ di chuyển dữ liệu hoặc đồng bộ giữa cơ sở dữ liệu cùng hoặc khác loại |
| **Phạm vi**               | Tự động chuyển đổi cấu trúc cơ sở dữ liệu, view, trigger, stored procedures, functions | Di chuyển dữ liệu bảng, xử lý sao chép dữ liệu online hoặc offline |
| **Di chuyển schema**      | Có, tự động chuyển đổi và gia công mã nguồn database               | Không, cần schema đã triển khai trên đích trước khi chạy DMS  |
| **Di chuyển dữ liệu**      | Không trực tiếp, chỉ hỗ trợ chuyển đổi schema                      | Có, hỗ trợ di chuyển, đồng bộ dữ liệu đầy đủ hoặc thay đổi (CDC) |
| **Sử dụng phổ biến**       | Heterogeneous database migration, chuyển đổi phức tạp liên quan schema | Di chuyển dữ liệu homogenous hoặc heterogeneous, đồng bộ dữ liệu liên tục |
| **Độ phức tạp dữ liệu**    | Thường dùng cho hệ dữ liệu phức tạp, data warehouse               | Dùng cho các workload nhỏ tới vừa, hoặc bổ trợ cho SCT        |


## AWS DataSync là gì?
AWS DataSync là một dịch vụ truyền dữ liệu trực tuyến được quản lý hoàn toàn bởi AWS, giúp đơn giản hóa, tự động hóa và tăng tốc quá trình truyền dữ liệu lớn và phức tạp một cách an toàn giữa lưu trữ tại chỗ (on-premises), các dịch vụ lưu trữ AWS và các đám mây khác.

**Concept** 
- DataSync sử dụng tác tử (agent) để truy cập hệ thống lưu trữ tại chỗ hoặc các đám mây khác, sau đó truyền dữ liệu tới các dịch vụ lưu trữ của AWS như Amazon S3, Amazon EFS, hoặc Amazon FSx.
- Có khả năng tối ưu băng thông, tự động xử lý các công việc đồng bộ dữ liệu, giảm thiểu việc thiết lập phức tạp và quản lý truyền tải.

**Features**  
- Hỗ trợ truyền dữ liệu nhanh, an toàn với mã hóa khi truyền và kiểm tra tính toàn vẹn của dữ liệu.
- Tự động đồng bộ hóa dữ liệu, phát hiện và sao chép các thay đổi mới kể từ lần truyền trước.
- Hỗ trợ truyền dữ liệu từ hệ thống lưu trữ on-premises, edge, hoặc các dịch vụ đám mây khác sang AWS.
- Hỗ trợ lên lịch truyền tải, quản lý tác vụ, giám sát trạng thái và báo cáo.
- Có thể truyền dữ liệu trực tiếp vào Amazon VPC qua VPC endpoints.
- Hỗ trợ truyền dữ liệu sang tất cả lớp lưu trữ của S3, kể cả các lớp lưu trữ lạnh như Glacier.
- Tích hợp với AWS CloudWatch, EventBridge để tự động hóa và giám sát.

## AWS CloudFormation là gì?
AWS CloudFormation là dịch vụ của AWS cho phép người dùng mô hình hóa và tự động hóa việc tạo lập, cấu hình và quản lý toàn bộ hạ tầng AWS dưới dạng mã (Infrastructure as Code – IaC).

AWS CloudFormation là một dịch vụ của Amazon Web Services giúp tự động tạo và quản lý toàn bộ hạ tầng (như máy chủ, mạng, cơ sở dữ liệu,...) trên đám mây bằng cách sử dụng mã nguồn (code).

**Giải thích dễ hiểu và tưởng tượng**  
Hãy tưởng tượng bạn muốn xây một ngôi nhà. Thay vì tự tay xây từng viên gạch, CloudFormation giống như một bản thiết kế rất chi tiết, chỉ rõ từng bước để xây nhà: nên đặt cửa sổ ở đâu, bao nhiêu phòng, các ống nước đi qua chỗ nào,... Bạn chỉ cần viết hoặc chọn bản thiết kế này, rồi giao cho nhóm xây dựng thực hiện. Họ sẽ xây ngôi nhà đúng theo bản thiết kế mà bạn đưa.

Trong thế giới công nghệ, nhà chính là hệ thống tài nguyên AWS (ví dụ: máy chủ EC2, cơ sở dữ liệu RDS, mạng VPC...), bản thiết kế là file template (định dạng JSON hoặc YAML). CloudFormation sẽ "xây nhà" tự động cho bạn theo bản thiết kế đó.

**Định nghĩa**  
Với CloudFormation, người dùng viết các template cấu hình hạ tầng dưới dạng file JSON hoặc YAML, mô tả chi tiết các tài nguyên AWS cần triển khai như EC2, RDS, VPC, Load Balancer,... AWS CloudFormation sẽ tự động thực hiện việc cấp phát, cấu hình tài nguyên theo đúng thứ tự phụ thuộc đã định nghĩa trong template đó.

**Các đặc điểm chính**  
- Mô hình IaC: Quản lý hạ tầng thông qua mã nguồn, giúp tái sử dụng, kiểm soát phiên bản và tự động hóa.
- Quản lý Stack: Tất cả tài nguyên tạo thành từ một template được gom lại thành stack để dễ quản lý.
- Change Sets: Cho phép xem trước các thay đổi trong hạ tầng trước khi áp dụng, giúp tránh lỗi khi cập nhật.
- Tự động hóa và nhất quán: Giúp giảm sự sai sót, tiết kiệm thời gian triển khai so với thao tác thủ công.
- Hỗ trợ rộng: Bao gồm hầu hết dịch vụ AWS, có thể mở rộng bằng các resource custom hoặc third-party.

**Use case**  
- Tự động tạo và cập nhật các môi trường sản xuất, phát triển, thử nghiệm.
- Quản lý và tái tạo hạ tầng phức tạp dễ dàng, đảm bảo nhất quán.
- Hỗ trợ DevOps và CI/CD cho việc triển khai hạ tầng tự động.

Tóm lại, AWS CloudFormation giúp đơn giản hóa việc quản lý và triển khai hạ tầng trên AWS bằng cách cho phép mô tả hạ tầng dưới dạng mã nguồn, từ đó tự động hóa việc xây dựng và duy trì hạ tầng một cách chính xác và hiệu quả.

## AWS Private 5G là gì?
AWS Private 5G là dịch vụ quản lý mạng 5G riêng được AWS cung cấp, cho phép doanh nghiệp xây dựng và triển khai một mạng di động 5G nội bộ, độc lập hoặc kết hợp với mạng công cộng, với toàn bộ phần cứng, phần mềm và mạng lưới được quản lý qua đám mây AWS.

![alt text](image-11.png)

**Feature**  
- Mạng 5G riêng tư: Doanh nghiệp có mạng 5G riêng, không chia sẻ tài nguyên với mạng công cộng.
- Bảo mật cao: Toàn quyền kiểm soát và bảo vệ dữ liệu, thiết bị và ứng dụng trên mạng.
- Hiệu suất và độ trễ thấp: Hỗ trợ các ứng dụng yêu cầu tốc độ truyền nhanh và phản hồi tức thời như tự động hóa nhà máy, IoT công nghiệp, robot.
- Triển khai nhanh: AWS cung cấp phần cứng, phần mềm, SIM và dịch vụ tích hợp sẵn, giúp thiết lập mạng chỉ trong vài ngày thay vì hàng tháng.
- Tùy chỉnh linh hoạt: Dễ dàng mở rộng, điều chỉnh quy mô và quản lý mạng theo nhu cầu sử dụng thực tế.
- Giải pháp đám mây: Mạng được quản lý và vận hành trên nền tảng AWS, hỗ trợ giám sát, bảo trì và nâng cấp tự động.

**Use case**  
- Nhà máy thông minh, tự động hóa công nghiệp.
- Đô thị thông minh với nhiều thiết bị được kết nối.
- Các môi trường yêu cầu mạng riêng tư với độ tin cậy và bảo mật cao.


## Amazon MQ là gì?
Amazon MQ là dịch vụ trình truyền tải thông điệp (message broker) được quản lý hoàn toàn trên AWS, hỗ trợ hai công nghệ nguồn mở phổ biến: Apache ActiveMQ và RabbitMQ.

Amazon MQ giúp các ứng dụng, hệ thống khác nhau giao tiếp và trao đổi dữ liệu thông qua các hàng đợi (queues) và chủ đề (topics) bằng cách trung gian xử lý và truyền tin nhắn một cách an toàn, độ trễ thấp.

**Feature**  
- Quản lý hoàn toàn dịch vụ broker, giảm bớt gánh nặng về thiết lập, vận hành, bảo trì và bảo mật.
- Hỗ trợ chuẩn các giao thức và API phổ biến như JMS, NMS, AMQP, MQTT, OpenWire, STOMP.
- Có khả năng tích hợp dễ dàng với các hệ thống hiện có sử dụng ActiveMQ hoặc RabbitMQ mà không cần viết lại mã.
- Đảm bảo độ sẵn sàng cao với khả năng phục hồi và replica trên các vùng sẵn sàng AWS.
- Quản lý việc nâng cấp phần mềm, cập nhật vá lỗi tự động.
- Tích hợp với AWS Lambda, các dịch vụ AWS khác để xây dựng kiến trúc event-driven.

**Use case**  
- Giải pháp truyền tin nhắn cho các ứng dụng phân tán, microservices.
- Trung gian giao tiếp giữa các hệ thống đa dạng công nghệ.
- Tối ưu hóa xử lý bất đồng bộ, giảm tải cho hệ thống chính.
- Đảm bảo tính nhất quán thông tin qua việc quản lý tin nhắn với độ trễ thấp.

Tóm lại, Amazon MQ giúp doanh nghiệp dễ dàng triển khai, vận hành dịch vụ message broker nguồn mở trên đám mây AWS, giảm tối đa công tác vận hành kỹ thuật và tăng độ tin cậy cho hệ thống truyền tải tin nhắn của các ứng dụng phân tán

## Các DR strategies
1. Backup and Restore (Sao lưu và Phục hồi):
    - Sao lưu dữ liệu và cấu hình hệ thống định kỳ.
    - Khi có thảm họa, phục hồi hệ thống bằng việc khôi phục từ bản sao lưu.
    - Chi phí thấp nhất nhưng thời gian phục hồi (RTO) dài hơn, phù hợp với các hệ thống không yêu cầu hoạt động liên tục.
    - AWS dịch vụ liên quan: AWS Backup, Amazon S3, Glacier.
2. Pilot Light:
    - Giữ một phần "cốt lõi" của hệ thống chạy liên tục ở vùng AWS khác.
    - Chỉ duy trì các thành phần quan trọng và dữ liệu cần thiết, khi xảy ra sự cố mới mở rộng quy mô các thành phần còn lại.
    - RTO nhanh hơn Backup and Restore, chi phí trung bình.
    - AWS thích hợp dùng: AWS CloudFormation để tự động triển khai cơ sở hạ tầng phụ trợ, AWS Database Migration Service (DMS) để đồng bộ dữ liệu.
3. Warm Standby:
    - Sao chép hầu hết các thành phần hệ thống đến một vùng AWS khác và duy trì hoạt động ở quy mô nhỏ (chế độ chờ).
    - Khi thảm họa xảy ra, mở rộng để trở thành môi trường chính.
    - RTO nhanh, chi phí cao hơn Pilot Light.
    - AWS kết hợp dịch vụ: Auto Scaling, Elastic Load Balancer, Amazon RDS.
4. Hot Standby (Multi-Site Active-Active):
    - Tất cả thành phần hệ thống chạy đầy đủ và đồng thời trên nhiều vùng AWS.
    - Cho phép cân bằng tải và sẵn sàng cao tối đa.
    - RTO rất nhanh nhưng chi phí cao nhất.
    - Phù hợp cho ứng dụng yêu cầu sẵn sàng tuyệt đối.

**Đánh giá ứng dụng trên AWS:**  
- AWS cung cấp các dịch vụ như AWS Elastic Disaster Recovery, AWS Backup, Amazon Route 53, CloudFormation,... hỗ trợ triển khai các chiến lược trên.
- AWS Elastic Disaster Recovery hỗ trợ sao chép và phục hồi toàn bộ hệ thống nhanh chóng.
- AWS Database Migration Service giúp đồng bộ dữ liệu khi thực hiện Pilot Light hoặc Warm Standby.
- Lựa chọn chiến lược DR phụ thuộc vào yêu cầu RTO, RPO và ngân sách của doanh nghiệp.


## Amazon EC2 là gì?
Amazon EC2 (Elastic Compute Cloud) là dịch vụ máy chủ ảo (Virtual Server) trên nền tảng đám mây của Amazon Web Services (AWS). Người dùng có thể thuê các máy chủ ảo này để chạy ứng dụng, lưu trữ dữ liệu hoặc xử lý các tác vụ tính toán mà không cần phải đầu tư mua phần cứng vật lý.

- **Instance families**  
    AWS EC2 Instance families là các nhóm phiên bản máy chủ ảo được thiết kế và tối ưu nhằm phục vụ các nhu cầu tính toán khác nhau. Mỗi family tập trung vào một mục tiêu cụ thể, giúp người dùng chọn lựa loại máy phù hợp nhất với công việc cần làm.
    ![alt text](image-12.png)  
    
    | Family       | Tên đầy đủ               | Đặc điểm chính                          | Use case thường gặp                                  | Mẹo nhớ                        |
    |--------------|--------------------------|---------------------------------------|----------------------------------------------------|-------------------------------|
    | M (M5, M6i…) | General Purpose          | Cân bằng CPU, RAM, Network             | Web server, App server, Small DB, Enterprise app   | M = Mainstream (đa dụng)       |
    | R (R5, R6g…) | Memory Optimized         | Nhiều RAM hơn, tối ưu cho workload in-memory | In-memory DB (Redis, Memcached), Big DB (MySQL, Oracle), Real-time analytics | R = RAM                      |
    | T (T3, T4g…) | Burstable General Purpose| Rẻ, baseline thấp, có burst CPU khi cần| Dev/Test, Blog, Small web app, Lightweight DB      | T = Tiny/cheap                |
    | C (C5, C6i…) | Compute Optimized        | CPU mạnh, hiệu năng cao               | Batch processing, HPC, Machine learning inference   | C = Compute                  |
    | I (I3, I4i…) | Storage Optimized        | Tối ưu I/O ổ đĩa cục bộ nhanh         | NoSQL DB, Data warehousing, OLTP                    | I = I/O intensive            |
    | P (P3, P4)   | Accelerated Computing    | GPU mạnh, xử lý đồ họa, AI             | Deep learning, Video rendering                       | P = Processor (GPU)          |

- **Auto Scaling Group (ASG)**  
    Auto Scaling Group (ASG) là một tính năng của AWS EC2, giúp tự động mở rộng hoặc thu nhỏ số lượng các instance EC2 dựa trên nhu cầu thực tế của ứng dụng hoặc tải hệ thống. ASG quản lý một nhóm các máy chủ EC2 và tự động thêm hoặc gỡ bỏ các instance để đảm bảo ứng dụng chạy ổn định và tối ưu chi phí. Vậy có thể nói ASG nằm trong hệ sinh thái EC2 nhưng là một dịch vụ quản lý theo nhóm các instance EC2.
    - Scale Out / Scale In (Scaling Horizontal - Ngang):  
        - Thêm (scale out) hoặc giảm (scale in) số lượng instance EC2 dựa trên tải hệ thống. Ví dụ khi có nhiều user truy cập, ASG sẽ tăng thêm số lượng máy chủ EC2 để xử lý, khi tải giảm sẽ thu nhỏ lại để tiết kiệm chi phí.
    - Scale Up / Scale Down (Scaling Vertical - Dọc):
        - Không phải ASG tự động làm được, nhưng có thể kết hợp thay đổi loại instance (ví dụ từ m5.large (2 vCPU, 8 GB RAM) thành m5.2xlarge (8 vCPU, 32 GB RAM)) để nâng cao hoặc giảm hiệu năng tính toán. Đây là việc nâng cấp cấu hình của từng instance riêng lẻ.
        - Cần dựa trên CloudWatch metrics như CPUUtilization, NetworkIn/Out, Disk IO, và memory (nếu cài CloudWatch Agent).

- **Spot, Reserved, Savings Plans cho tối ưu chi phí (optimized cost)**  
    - On-Demand Instances (Instance theo yêu cầu):
        - Trả tiền theo giờ hoặc giây sử dụng.
        - Không cần cam kết dài hạn, linh hoạt tăng giảm công suất.
        - Phù hợp cho workload ngắn hạn, khó dự đoán.
    - Reserved Instances (RI - Instance đặt trước):
        - Cam kết sử dụng trong 1 hoặc 3 năm để được giảm giá lớn (lên đến 75%).
        - Phù hợp cho workload ổn định, dự đoán được.
        - Có 3 loại: Standard RI (giảm giá lớn nhưng ít linh hoạt), Convertible RI (linh hoạt đổi loại), Scheduled RI (lịch sử dụng theo khung giờ cố định).
    - Savings Plans:
        - Mua cam kết sử dụng trong 1 hoặc 3 năm để giảm giá, linh hoạt hơn RI.
        - Gồm Compute Savings Plans (áp dụng cho nhiều instance và dịch vụ) và EC2 Instance Savings Plans (áp dụng cho loại instance cụ thể).
        - Giúp tiết kiệm chi phí lên đến 72%.
            | Tiêu chí              | Savings Plans                                                         | Scheduled Reserved Instances (Scheduled RI)                                   |
            |-----------------------|----------------------------------------------------------------------|----------------------------------------------------------------|
            | Khái niệm             | Cam kết sử dụng dịch vụ tính toán theo chi phí cố định (1 hoặc 3 năm), linh hoạt hơn RI truyền thống | RI đặt lịch sẵn giờ bật/tắt instance cố định trong một khoảng thời gian có lịch trình cụ thể |
            | Linh hoạt về instance | Cho phép thay đổi loại instance, kích thước, vùng, hệ điều hành,... tùy theo loại Savings Plans | Chỉ chạy theo lịch cố định, loại instance, vùng cố định như đã đăng ký |
            | Đối tượng áp dụng      | EC2, Lambda, Fargate                                                 | Chỉ dành cho EC2, theo lịch sử dụng cố định                     |
            | Lợi ích chính          | Giảm chi phí đến 66-72%, tiết kiệm chi phí linh hoạt, dễ quản lý hơn | Giảm chi phí khi workload chạy theo khung giờ cố định, tránh phí cho thời gian không sử dụng |
            | Trường hợp dùng       | Khi có nhu cầu sử dụng dịch vụ liên tục hoặc thay đổi kiểu instance một cách linh hoạt | Khi biết chính xác workload chạy trong một khoảng thời gian cố định, không thay đổi lịch   |
            | Nguồn lực quản lý     | Ít phức tạp, không cần lên kế hoạch chi tiết từng instance           | Cần lên kế hoạch chi tiết lịch chạy, phù hợp với các công việc theo lịch định kỳ |

    - Spot Instances:
        - Sử dụng tài nguyên dư thừa của AWS với giá rẻ (giảm đến 90%).
        - Có thể bị lấy lại (interrupt) bất cứ lúc nào nên thích hợp workload không quan trọng thời gian hoặc có thể tạm dừng.
    - Dedicated Hosts và Dedicated Instances:
        - Máy chủ vật lý hoặc instance ảo dành riêng cho khách hàng.
        - Làm tăng mức độ kiểm soát và tuân thủ về mặt license phần mềm.

## AWS Budgets là gì?
AWS Budgets là một dịch vụ miễn phí của AWS giúp người dùng quản lý và kiểm soát chi phí trên nền tảng đám mây AWS. Với AWS Budgets, người dùng có thể:
- Thiết lập ngân sách chi phí hoặc mức sử dụng tùy chỉnh cho các dịch vụ AWS.
- Theo dõi chi phí và mức sử dụng theo thời gian thực hoặc dự báo.
- Nhận cảnh báo qua email hoặc thông báo SNS khi chi phí hoặc mức sử dụng vượt quá ngưỡng đã định hoặc dự báo sẽ vượt quá.
- Tạo các hành động tự động để kiểm soát tài nguyên (ví dụ: tắt EC2 khi vượt ngưỡng).

AWS Budgets giúp doanh nghiệp tối ưu hóa chi phí, đảm bảo các dự án hoạt động trong phạm vi ngân sách, và quản lý tài nguyên hiệu quả hơn.

**Các loại Budget phổ biến gồm:**
- Cost Budget: theo dõi chi phí tổng thể.
- Usage Budget: theo dõi mức sử dụng dịch vụ cụ thể như EC2, S3.
- Savings Plans Budget: theo dõi việc sử dụng Savings Plans.
- Reservation Budget: theo dõi việc sử dụng Reserved Instances.

**Khác biệt giữa AWS Cost (Cost & Usage Reports), Cost Explorer và Budgets:**  
| Tiêu chí               | AWS Cost & Usage Reports (Cost)                                   | AWS Cost Explorer                                        | AWS Budgets                                              |
|------------------------|------------------------------------------------------------------|----------------------------------------------------------|----------------------------------------------------------|
| Mục đích               | Cung cấp báo cáo chi tiết, thô về chi phí và sử dụng dịch vụ AWS theo từng tài nguyên | Phân tích và trực quan hóa chi phí quá khứ, giúp hiểu sâu về mẫu chi tiêu | Đặt ngân sách, theo dõi chi phí theo thời gian thực, cảnh báo khi vượt ngưỡng |
| Chi tiết dữ liệu        | Rất thô, chi tiết theo từng giờ, từng tài nguyên, dùng để báo cáo hoặc tích hợp | Dữ liệu đã xử lý, tóm tắt giúp phân tích và báo cáo dễ dàng hơn | Dữ liệu tổng hợp so với ngân sách đã đặt, hỗ trợ dự báo và cảnh báo |
| Mục đích dùng           | Phân tích tài chính sâu, tích hợp với hệ thống quản lý tài chính bên ngoài | Tìm hiểu, theo dõi các xu hướng sử dụng, tối ưu hóa chi phí | Kiểm soát chi phí và ngân sách, phòng tránh vượt chi tiêu |
| Phức tạp sử dụng        | Phức tạp, cần kỹ thuật để xử lý và phân tích báo cáo thô          | Dễ sử dụng hơn với giao diện trực quan                     | Dễ sử dụng cho việc thiết lập và theo dõi ngân sách        |
| Tính năng cảnh báo      | Không có cảnh báo                                                | Không có cảnh báo trực tiếp                                | Hỗ trợ cảnh báo qua email, SMS khi vượt ngưỡng             |



## AWS Cost Explorer là gì?
AWS Cost Explorer là công cụ của AWS giúp người dùng theo dõi, phân tích và quản lý chi phí cũng như mức sử dụng dịch vụ AWS theo thời gian thông qua giao diện trực quan và báo cáo đa dạng.

**Feature**  
- Phân tích chi phí và mức sử dụng theo dịch vụ, tài khoản, vùng, thẻ (tag), hoặc thao tác API.
- Cung cấp các chỉ số chi phí như Unblended Cost, Amortized Cost, Net Amortized Cost, và Usage Quantity.
- Xem báo cáo sử dụng và chi phí hàng ngày hoặc hàng tháng với các biểu đồ sinh động.
- Dự báo chi phí dựa trên dữ liệu lịch sử dùng thuật toán machine learning.
- Hỗ trợ phân tích chi phí dành cho các gói Reserved Instances (RI) và Savings Plans (SP).
- Tích hợp tính năng Cost Anomaly Detection để phát hiện biến động chi phí bất thường.
- Hỗ trợ tạo báo cáo chi tiết theo thẻ (tag) để quản lý chi phí theo nhóm dự án, môi trường, phòng ban.
- Hỗ trợ truy cập dữ liệu qua API để tích hợp với các công cụ BI và quản lý tài chính.

**Use Case**  
- Theo dõi chi phí hàng ngày, phát hiện và cảnh báo khi chi phí vượt ngưỡng dự kiến.
- Phân tích phân bổ chi phí theo dự án, nhóm người dùng hoặc các dịch vụ AWS khác nhau.
- Lập kế hoạch ngân sách và dự báo chi phí tương lai.
- Hỗ trợ quản lý và tối ưu hóa sử dụng các tài nguyên AWS hiệu quả hơn.

## AWS Cost & Usage Reports (Cost) là gì?
AWS Cost & Usage Reports (CUR) là một dịch vụ của AWS cung cấp bộ báo cáo chi phí và mức độ sử dụng dịch vụ AWS chi tiết và đầy đủ nhất. CUR cho phép người dùng nhận báo cáo theo định dạng CSV, cập nhật hàng ngày hoặc nhiều lần mỗi ngày, lưu trữ trên Amazon S3 bucket do người dùng chỉ định.

**Feature** 
- Cung cấp dữ liệu chi phí và mức độ sử dụng theo từng sản phẩm, từng loại sử dụng, tài nguyên cụ thể, thẻ (tag) do người dùng định nghĩa.
- Có thể xem dữ liệu theo giờ, ngày hoặc tháng.
- Dữ liệu rất chi tiết và thô, là nguồn độ tin cậy cao để phân tích sâu hoặc tự động hóa quản lý chi phí.
- Hỗ trợ tích hợp với các dịch vụ phân tích dữ liệu như Amazon Athena, Redshift, QuickSight.
- Báo cáo cập nhật theo ngày, bao gồm cả các chỉnh sửa sau khi thanh toán như hoàn tiền, chi phí hỗ trợ.

**Usecase**
- Giúp doanh nghiệp kiểm soát và phân tích chi phí AWS một cách chi tiết nhất.
- Hỗ trợ việc dự báo, tối ưu chi phí, và phát hiện các chi phí bất thường.
- Là nguồn dữ liệu thô để xây dựng báo cáo tùy chỉnh hoặc tích hợp hệ thống tài chính.

## Active Directory là gì?
Active Directory (AD) là một dịch vụ thư mục do Microsoft phát triển, được tích hợp trong hệ điều hành Windows Server, nhằm quản lý tập trung người dùng, máy tính và các tài nguyên mạng trong môi trường Windows Domain.

**Feature**  
- AD lưu trữ dữ liệu theo dạng các đối tượng (objects) như người dùng (user), nhóm (group), máy tính (computer), thiết bị, ứng dụng.
- Máy chủ chạy dịch vụ AD Domain Services (AD DS) gọi là domain controller (bộ điều khiển miền), chịu trách nhiệm xác thực và ủy quyền truy cập cho người dùng và thiết bị trong mạng.
- AD cho phép quản lý tập trung, cung cấp các chính sách bảo mật và cơ chế xác thực, ủy quyền hiệu quả trên toàn hệ thống.
- Hỗ trợ cơ chế Single Sign-On (đăng nhập một lần) giúp người dùng truy cập các tài nguyên mạng mà không cần đăng nhập lại.

**Usecase**  
- Quản lý tập trung người dùng, nhóm và quyền truy cập.
- Cung cấp mô hình phân quyền linh hoạt và bảo mật cho các tài nguyên mạng.
- Giúp triển khai chính sách bảo mật, cập nhật phần mềm trên nhiều máy cùng lúc.
- Tích hợp với nhiều dịch vụ mạng khác như chứng thực, quản lý danh tính, quyền truy cập.


## AWS Directory Service là gì?
AWS Directory Service là dịch vụ thư mục của Amazon Web Services cho phép người dùng dễ dàng kết nối và quản lý các tài nguyên AWS với [Active Directory](./ExerciseAws.md#active-directory-là-gì) (AD), hệ thống quản lý danh tính và truy cập phổ biến của Microsoft.
**Feature**  
- Cung cấp Microsoft [Active Directory](./ExerciseAws.md#active-directory-là-gì) (Microsoft AD) được quản lý toàn phần trên đám mây AWS.
- Hỗ trợ mở rộng [Active Directory](./ExerciseAws.md#active-directory-là-gì) tại chỗ (on-premises) lên AWS mà không cần đồng bộ hoặc sao chép dữ liệu.
- Cho phép người dùng và máy tính AWS truy cập tài nguyên bằng thông tin đăng nhập AD quen thuộc.
- Đảm bảo tính bảo mật cao, độ sẵn sàng và khả năng mở rộng linh hoạt của AWS.
- Hỗ trợ các tiêu chuẩn như Group Policy, Multi-directional Trusts, Single Sign-On (SSO).

**Các tùy chọn dịch vụ thư mục trong AWS Directory Service:**  
- AWS Managed Microsoft AD: Phiên bản [Active Directory](./ExerciseAws.md#active-directory-là-gì) gốc do AWS quản lý, thích hợp cho các doanh nghiệp cần đầy đủ tính năng AD.
- AD Connector: Kết nối AWS với AD tại chỗ để người dùng có thể sử dụng tài khoản AD hiện có.
- Simple AD: Directory nhỏ dựa trên Samba 4, phù hợp cho môi trường có quy mô nhỏ hơn và ít yêu cầu phức tạp.

## Ví dụ giúp hình dung sự khác nhau giữa AWS Directory Service và AWS Single Sign-On (SSO) và AWS organization  
- **AWS Directory Service (AWS Managed Microsoft AD)** 
    - Giả sử công ty có một hệ thống Active Directory tại chỗ với hàng trăm nhân viên, các máy tính và ứng dụng.
    - Công ty muốn di chuyển cơ sở hạ tầng sang AWS nhưng vẫn duy trì được các tài khoản, nhóm, chính sách bảo mật như trên môi trường hiện tại.
    - AWS Directory Service cung cấp một dịch vụ Microsoft Active Directory được quản lý trên đám mây, cho phép mở rộng hoặc đồng bộ hóa AD từ on-premises lên AWS.
    - Người dùng đăng nhập vào máy tính, ứng dụng AWS bằng tài khoản quen thuộc trong AD, sử dụng chính sách nhóm (Group Policy), đăng nhập một lần (SSO) dựa trên Kerberos, LDAP như trước đây.
    - Ví dụ: một nhân viên trong công ty dùng tài khoản AD để đăng nhập AWS WorkSpaces hoặc truy cập các máy chủ EC2 trong AWS.
- **AWS Single Sign-On (AWS SSO)**  
    - Giả sử công ty có nhiều ứng dụng đa dạng, không chỉ trên AWS mà còn có các ứng dụng SaaS như Salesforce, Jira, Slack, Gmail...
    - AWS SSO cung cấp dịch vụ đăng nhập một lần (SSO) cho phép người dùng đăng nhập một lần duy nhất và truy cập được tất cả các ứng dụng, tài khoản AWS đa dạng.
    - Thay vì quản lý tài khoản riêng rẽ cho mỗi ứng dụng, người dùng sử dụng tài khoản AWS SSO hoặc liên kết tới AD bên ngoài để được xác thực.
    - Ví dụ: nhân viên đăng nhập một lần và sau đó có thể truy cập đồng thời AWS Management Console, Salesforce và Slack mà không phải đăng nhập lại lần nữa.
- **AWS Organizations**  
    - Một công ty lớn có nhiều phòng ban và dự án khác nhau. Mỗi phòng ban hoặc dự án sẽ được tạo một tài khoản AWS riêng biệt để quản lý tài nguyên, chi phí và phân quyền riêng biệt.
        - Phòng ban IT có tài khoản AWS riêng để quản lý cơ sở hạ tầng mạng, máy chủ, bảo mật.
        - Phòng ban phát triển có tài khoản riêng để xây dựng ứng dụng, chạy thử nghiệm.
        - Phòng ban marketing có tài khoản riêng để triển khai các công cụ quảng cáo, website, phân tích dữ liệu.
    - Với AWS Organizations, công ty này dùng một tài khoản quản lý gốc (management account) để tập trung điều hành, quản lý tất cả các tài khoản trên:
        - Tổng hợp hóa đơn và kiểm soát chi phí cho toàn bộ tổ chức.
        - Áp dụng chính sách bảo mật chung, hạn chế quyền trên toàn tổ chức hoặc theo nhóm tài khoản bằng chính sách kiểm soát dịch vụ (SCP).
        - Tạo và loại bỏ tài khoản AWS dễ dàng theo nhu cầu.
        - Quản lý theo cấu trúc phân cấp bằng cách gom các tài khoản vào các đơn vị tổ chức (OU) như: môi trường production, thử nghiệm, tài khoản dành cho đội ngũ vận hành, marketing, v.v.


## Amazon EMR (Elastic MapReduce) là gì?
Amazon EMR (Elastic MapReduce) là dịch vụ quản lý cụm tính toán trên đám mây của AWS, cho phép xử lý và phân tích dữ liệu lớn (big data).
Nó giúp bạn chạy những framework xử lý dữ liệu khổng lồ như:
- **Hadoop** (MapReduce).
    - Kịch bản: Bạn có bộ dữ liệu văn bản cực lớn, muốn đếm tần suất xuất hiện của mỗi từ (word count).
    - Cách chạy: Viết chương trình MapReduce (mapper, reducer).
    - Cách hoạt động:
        - Mapper: chia dữ liệu → phát ra cặp (từ, 1).
        - Reducer: tổng hợp các cặp để tính số lần xuất hiện.
        - Kết quả được ghi ra HDFS hoặc S3.
    - Ưu điểm: Truyền thống, ít dùng hơn Spark vì chậm (dùng nhiều I/O).
- **Spark** (xử lý in-memory, real-time, batch).
    - Kịch bản: Bạn có 1 file log 1 TB lưu trên S3, muốn tính số người dùng active mỗi ngày.
    - Cách chạy: Viết Spark job bằng Python/Scala (sử dụng SparkSQL hoặc DataFrame API).
    - Cách hoạt động:
        - Leader node nhận job → chia thành nhiều task.
        - Core/task node xử lý từng partition của file log song song.
        - Kết quả trả về (ví dụ bảng tổng hợp) được ghi ra S3.
    - Ưu điểm: Rất nhanh nhờ in-memory processing.
- **Hive** (query data bằng SQL trên Hadoop).
    - Kịch bản: Bạn có dữ liệu clickstream (người dùng click trên website) lưu trên S3, muốn chạy truy vấn SQL để biết tỉ lệ chuyển đổi (conversion rate).
    - Cách chạy: Viết SQL query (HiveQL).
    - Cách hoạt động:
        - Hive dịch SQL → thành job chạy trên Hadoop hoặc Spark.
        - Leader node điều phối, core/task node xử lý.
    - Ưu điểm: Dành cho analyst quen SQL, không cần code phức tạp.
- **Presto**, v.v.  

Nói ngắn gọn: EMR là 1 cụm cluster chạy trên EC2, được tối ưu để xử lý khối lượng dữ liệu lớn (data lake, log, clickstream, IoT data…).

**Feature**  
- **Master node:** điều phối job, quản lý cluster.
- **Core node:** xử lý data và lưu HDFS.
- **Task node:** chỉ xử lý (không lưu trữ).    

    Và quan trọng: Spark job, Hive job, Hadoop job đều chạy trên cùng 1 cụm EMR này, chỉ khác framework được sử dụng. AWS cài sẵn nhiều framework, bạn chọn framework nào thì job sẽ chạy bằng cái đó.
    ![alt text](image-13.png)

**Ưu điểm nổi bật:**  
- Mở rộng linh hoạt, có thể tự động tăng giảm tài nguyên theo nhu cầu.
- Tích hợp tốt với các dịch vụ khác như S3, DynamoDB, Redshift.
- Cung cấp môi trường quản lý tập trung, giúp dễ vận hành, bảo trì.
- Tăng tốc xử lý các công việc phân tích, báo cáo, khai phá dữ liệu, dự đoán, học máy.

**Use case**  
- Xử lý log lớn, dữ liệu từ thiết bị IoT, phân tích hành vi người dùng.
- Xây dựng pipeline ETL chuyển đổi, xử lý dữ liệu lớn.
- Phân tích dữ liệu tương tác, khai phá dữ liệu trong thời gian thực.

**Cách hình dung dễ hiểu về EMR cluster**
- EMR cluster = nhiều EC2 instance được gom lại thành 1 cụm. Vậy tại sao phải gộp thành cụm thay vì tách EC2 riêng?
    - Distributed processing (xử lý phân tán): Hadoop/Spark được thiết kế để chạy trên cụm (cluster), chia nhỏ job cho nhiều node. Nếu chỉ có 1 EC2 riêng lẻ thì mất ý nghĩa phân tán.
    - Managed service: AWS quản lý giúp bạn việc cài framework, phân phối job, retry khi 1 node hỏng, scaling node mới... Nếu bạn tự dựng EC2 riêng → bạn phải tự làm hết (rất phức tạp).
    - Scalability: Bạn có thể bắt đầu với cụm 3 node, sau đó tăng lên 30 node chỉ bằng vài click → scale out rất dễ.
    - Cost efficiency: Sau khi xử lý xong batch job (ví dụ phân tích log 1 TB), bạn có thể terminate cluster → chỉ trả tiền EC2 trong lúc chạy, không tốn phí duy trì server.
- Lợi ích: tận dụng distributed computing + scale dễ dàng + ít công quản trị.

**Một số setting của EMR**
1. EMR Runtime Roles
    - Khi bạn submit một job (Spark, Hive, Hadoop) vào EMR, job đó cần quyền để gọi các dịch vụ AWS khác (ví dụ: đọc/ghi S3, ghi log vào CloudWatch, đọc secret từ Secrets Manager…).
    - Trước đây, tất cả job đều dùng EC2 instance profile (tức IAM role gắn vào EC2 node trong cluster). Nhược điểm:
        - Quá rộng quyền → job nào cũng có quyền như nhau, kém bảo mật.
    - EMR runtime roles (mới hơn):
        - Bạn gán IAM role riêng cho từng job.
        - Khi job chạy, EMR thay vì dùng instance profile, nó sẽ assume role runtime đó.
        - Giúp phân quyền chi tiết: Team A chỉ được truy cập bucket A, Team B chỉ được truy cập Secrets Manager, v.v.
    - 👉 Runtime role = IAM role cho từng job, chứ không phải cho toàn cluster.
2. EMR Security Configuration
    - Đây là một bộ cấu hình bảo mật cho EMR cluster, bạn tạo trước rồi gán khi dựng cluster.
    - Trong security configuration, bạn có thể bật/tắt:
        - Encryption at rest (S3/HDFS/EBS data).
        - Encryption in transit (TLS cho traffic giữa nodes).
        - Kerberos authentication (xác thực tập trung).
        - Application scoped IAM roles (liên quan đến runtime roles ở trên).
    - 👉 Nó giống như một "policy template" bảo mật, đảm bảo toàn cluster tuân theo chuẩn.
3. EnableApplicationScopedIAMRole
    - Đây là một tùy chọn trong EMR Security Configuration.
    - Nếu bạn bật (true):
        - Các ứng dụng như Spark, Hive có thể sử dụng IAM role riêng biệt (runtime roles).
        - Cho phép bạn gán role theo job / theo ứng dụng.
    - Nếu bạn tắt (false):
        - Tất cả job/app chỉ dùng instance profile của cluster → ít linh hoạt hơn, không phân quyền chi tiết được.
    - 👉 Trong bài tập, yêu cầu "mỗi team chỉ truy cập đúng dịch vụ AWS cần thiết" → tức phải bật application-scoped IAM role và sử dụng runtime roles.
4. Long-running cluster
    - cụm EMR luôn chạy 24/7, bất kể có job hay không.
    - Dữ liệu HDFS tồn tại lâu dài (nếu không tắt cluster).
    - Không cần mất thời gian khởi tạo cluster mỗi lần chạy job.
    - Tốn chi phí rất nhiều vì phải trả tiền cho EC2, EBS, EMR charge cả ngày, kể cả 18 tiếng cluster nhàn rỗi khi workload chỉ chạy 6 tiếng/ngày.
    - Dễ lãng phí tài nguyên khi workload mang tính định kỳ, không liên tục.
5. Transient cluster
    - cụm EMR chỉ được tạo khi cần chạy job. Khi job hoàn tất, cluster tự động shutdown.
    - Chi phí tiết kiệm
    - Mỗi lần chạy job phải khởi tạo cluster mới (mất vài phút).
    - Không giữ dữ liệu HDFS sau khi cluster tắt, nên cần lưu data ở S3 hoặc external storage.

📌 **Tóm lại:** 
    - Runtime roles: gán cho từng job/team để hạn chế quyền.
    - Security configuration: gói cấu hình bảo mật toàn cluster.
    - EnableApplicationScopedIAMRole: bật để cho phép runtime roles hoạt động (job-level IAM role).

## AWS Backup là gì? 
AWS Backup là dịch vụ được quản lý đầy đủ bởi AWS, giúp tập trung và tự động hóa việc sao lưu (backup) và phục hồi dữ liệu trên các dịch vụ AWS cũng như trong môi trường kết hợp (hybrid), bao gồm cả dữ liệu on-premises.
- AWS Backup cung cấp nền tảng quản lý sao lưu tập trung cho nhiều loại tài nguyên khác nhau như Amazon EBS, RDS, DynamoDB, EFS và cả các máy ảo VMware ở môi trường on-premises.
- Dịch vụ này giúp tự động hóa lịch trình sao lưu, quản lý Chính sách sao lưu, bảo vệ dữ liệu, thực hiện kiểm tra khôi phục và theo dõi tuân thủ.
- Tất cả hoạt động sao lưu đều tập trung, dễ dàng vận hành, kiểm soát từ một giao diện quản lý duy nhất.

**Feature**  
- Tự động hóa sao lưu theo chính sách: Lên lịch sao lưu, định nghĩa quy tắc giữ và xóa bản sao lưu tự động.
- Hỗ trợ đa dịch vụ và môi trường: Sao lưu dữ liệu từ các dịch vụ AWS và môi trường on-premises (qua AWS Storage Gateway, VMware).
- Quản lý lifecycle: Chuyển dữ liệu sao lưu sang tầng lưu trữ cold để tiết kiệm chi phí.
- Mã hóa dữ liệu sao lưu: Tích hợp AWS KMS cho mã hóa bảo mật dữ liệu.
- Bảo vệ chống ransomware: Tạo bản backup không thể chỉnh sửa (immutable backup).
- Quản lý đa tài khoản và đa vùng: Hỗ trợ sao lưu chéo tài khoản và đa vùng AWS.
- Báo cáo và theo dõi: Giám sát trạng thái sao lưu, tạo báo cáo tuân thủ theo thời gian thực.
- Kiểm soát truy cập chi tiết: Phân quyền vận hành sao lưu và truy cập dữ liệu sao lưu độc lập với quyền của tài nguyên chính.

**Usecase**  
- Bảo vệ dữ liệu ứng dụng AWS: Sao lưu định kỳ cơ sở dữ liệu RDS, EBS, DynamoDB đảm bảo phục hồi nhanh khi có sự cố.
- Tuân thủ quy định: Lưu giữ bản sao lưu theo đúng chu kỳ bảo mật, pháp lý yêu cầu.
- Bảo vệ dữ liệu on-premises: Sao lưu máy ảo VMware hoặc file hệ thống từ tại chỗ lên AWS để dự phòng.
- Phục hồi sau thảm họa: Tự động khôi phục dữ liệu phục vụ hoạt động liên tục khi sự cố xảy ra.
- Tiết kiệm chi phí: Sử dụng tính năng lifecycle quản lý bản sao lưu giúp giảm chi phí lưu trữ.

## Amazon EventBridge là gì?
Amazon EventBridge là dịch vụ bus sự kiện phi máy chủ (serverless) của AWS, giúp kết nối và tích hợp các ứng dụng, dịch vụ AWS, và ứng dụng SaaS bên ngoài thông qua việc truyền và định tuyến sự kiện (events) theo thời gian thực.
- EventBridge cho phép các ứng dụng và dịch vụ tương tác với nhau bằng cách truyền các sự kiện từ nguồn (source) tới đích (target).
- Các sự kiện có thể đến từ nhiều nguồn như dịch vụ AWS (EC2, Lambda, S3...), ứng dụng SaaS (Zendesk, Datadog...), hoặc ứng dụng tùy chỉnh.
- Các sự kiện được định tuyến tới các mục tiêu như Lambda, SQS, SNS, Step Functions để xử lý tự động.

**Feature**  
- Tích hợp sẵn với hơn 200 nguồn sự kiện và hơn 20 đích sự kiện.
- Xây dựng kiến trúc hướng sự kiện với tính khử liên kết giữa sản xuất và tiêu thụ sự kiện, giúp phát triển nhanh và mềm dẻo hơn.
- Giao hàng sự kiện chính xác với khả năng tự động thử lại trong trường hợp thất bại.
- Hỗ trợ tạo các bus sự kiện tùy chỉnh và bus sự kiện từ ứng dụng SaaS.
- Có khả năng lưu trữ sự kiện bền vững qua nhiều vùng sẵn sàng (AZ).
- Tính năng lập lịch (EventBridge Scheduler) để tự động chạy các tác vụ định kỳ hoặc theo lịch cụ thể.

**Use case**  
- Kích hoạt các hàm Lambda để xử lý hoặc gửi cảnh báo khi có thay đổi trong các tài nguyên AWS.
- Tích hợp các ứng dụng đám mây và SaaS bằng cách truyền sự kiện qua EventBridge.
- Xây dựng các workflow tự động để phản ứng nhanh với các sự kiện kinh doanh hoặc hạ tầng.
- Sử dụng EventBridge Scheduler để tự động hóa công việc định kỳ như backup, gửi email, thống kê dữ liệu.

## AppFlow  là gì?
Amazon AppFlow là dịch vụ tích hợp dữ liệu được quản lý hoàn toàn của AWS, cho phép truyền dữ liệu một cách bảo mật và tự động giữa các ứng dụng phần mềm dạng dịch vụ (SaaS) như Salesforce, Slack, Marketo, ServiceNow, Zendesk... và các dịch vụ AWS như Amazon S3, Amazon Redshift mà không cần phải viết mã tùy chỉnh.
- Amazon AppFlow giúp kết nối và chuyển dữ liệu giữa nhiều ứng dụng SaaS với các dịch vụ AWS.
- Có thể chạy luồng dữ liệu theo lịch, theo sự kiện hoặc theo nhu cầu thủ công.
- Hỗ trợ các thao tác chuyển đổi, lọc, ánh xạ trường dữ liệu một cách mạnh mẽ ngay trong luồng truyền dữ liệu.
- Tự động mã hóa dữ liệu truyền và hỗ trợ AWS PrivateLink để truyền dữ liệu qua mạng riêng thay vì Internet công cộng, tăng cường bảo mật.

**Feature**  
- Tích hợp bảo mật tự động với mã hóa dữ liệu trong trạng thái nghỉ và khi truyền.
- Truyền dữ liệu đa chiều giữa nguồn SaaS và đích AWS như S3, Redshift, Snowflake,...
- Hỗ trợ chuyển đổi dữ liệu linh hoạt: lọc, xác thực, ánh xạ trường, hợp nhất, masking dữ liệu.
- Cấu hình dễ dàng, không cần viết mã, sử dụng UI trực quan hoặc API.
- Hỗ trợ dữ liệu lên đến 100GB mỗi luồng và có thể mở rộng.
- Đảm bảo quyền truy cập chi tiết với IAM và tích hợp với PrivateLink.

**UseCase**  
- Đồng bộ và sao lưu dữ liệu từ Salesforce, Marketo, Slack lên Amazon S3 để phân tích.
- Tạo các workflow dựa trên sự kiện giữa các ứng dụng SaaS và dịch vụ AWS.
- Làm sạch và chuẩn hóa dữ liệu từ nhiều nguồn khác nhau trước khi đưa vào kho dữ liệu.
- Tự động chuyển các dữ liệu khách hàng, cơ hội bán hàng từ ứng dụng CRM tới hệ thống báo cáo và phân tích trên AWS.
- Kết nối các ứng dụng SaaS để khai thác dữ liệu phục vụ học máy và phân tích dữ liệu nâng cao.

## Các loại EBS
| Volume type                | Mục đích chính                | IOPS (tối đa) | Throughput (MB/s) | IOPS phụ thuộc dung lượng? | Khi nào dùng                                        | Giá                                           |
|---------------------------|------------------------------|---------------|-------------------|---------------------------|---------------------------------------------------|----------------------------------------------|
| gp2 (General Purpose SSD, cũ)  | General purpose               | 16,000        | 250               | ✅ Có (3 IOPS/GB)          | Workload tầm trung, legacy app                    | Rẻ (nhưng kém linh hoạt)                     |
| gp3 (General Purpose SSD, mới)  | General purpose               | 16,000        | 1,000             | ❌ Không                   | Default choice cho hầu hết workload, cost-effective| Rẻ nhất (tiết kiệm 20% so với gp2)            |
| io1 (Provisioned IOPS SSD)     | Enterprise apps, DB            | 64,000        | 1,000             | ❌ Không                   | Database yêu cầu IOPS cao và ổn định               | Đắt hơn gp3                                  |
| io2 (Provisioned IOPS SSD, mới)| Mission-critical DB           | 500,000       | 1,000             | ❌ Không                   | Workload cực quan trọng, cần SLA cao (99.999%)     | Đắt nhất                                     |
| st1 (Throughput Optimized HDD) | Big data, log processing      | N/A           | 500               | ✅ Có                     | Streaming throughput, dữ liệu khối lượng lớn      | Rẻ                                          |
| sc1 (Cold HDD)                 | Archive, ít truy cập          | N/A           | 250               | ✅ Có                     | Workload rất ít truy cập, lưu trữ lâu dài          | Rẻ nhất                                      |


## AWS Security là gì?
AWS Security là tập hợp các dịch vụ, công cụ và tính năng của Amazon Web Services nhằm bảo vệ an ninh, quản lý rủi ro và tuân thủ bảo mật trên môi trường đám mây AWS. AWS cung cấp một khung bảo mật toàn diện, bao gồm nhận dạng người dùng, kiểm soát truy cập, giám sát, phát hiện và phản ứng với các mối đe dọa bảo mật, đảm bảo an toàn cho dữ liệu, ứng dụng và hạ tầng đám mây của khách hàng.

**Feature**   
- AWS Security Hub: Quản lý tập trung các cảnh báo bảo mật từ nhiều dịch vụ và bên thứ ba, tự động phân loại và ưu tiên các phát hiện bảo mật theo tiêu chuẩn tốt nhất như CIS, PCI-DSS.
- Amazon GuardDuty: Phát hiện mối đe dọa và phân tích hành vi bất thường trong môi trường AWS.
- AWS Identity and Access Management (IAM): Quản lý quyền và danh tính người dùng để kiểm soát truy cập chính xác.
- AWS Firewall Manager: Quản lý các quy tắc tường lửa trên quy mô lớn để bảo vệ hạ tầng.
- Amazon Inspector: Đánh giá điểm yếu trong ứng dụng và môi trường AWS.
- Amazon Macie: Giám sát và bảo vệ dữ liệu nhạy cảm như thông tin cá nhân.
- Tự động hóa phản ứng và khắc phục bảo mật: Tự động xử lý các sự cố bảo mật để giảm thời gian phản hồi.

**Usecase**  
- Rà soát và quản lý bảo mật: Liên tục quét, kiểm tra và đánh giá trạng thái bảo mật của tài khoản và tài nguyên AWS.
- Phân loại và ưu tiên các cảnh báo bảo mật: Giúp tập trung nguồn lực xử lý các mối đe dọa quan trọng nhất.
- Tuân thủ tiêu chuẩn bảo mật: Hỗ trợ doanh nghiệp đảm bảo tuân thủ các chuẩn mực ngành như PCI-DSS và CIS.
- Giám sát, phát hiện mối đe dọa và phản ứng kịp thời: Giúp bảo vệ môi trường AWS qua giám sát liên tục và tự động hóa phản ứng sự cố.
- Quản lý bảo mật đa tài khoản và đa đám mây: Tổng hợp thông tin bảo mật từ nhiều tài khoản hoặc môi trường đa đám mây để quản lý tập trung.
- Kiểm soát truy cập mạng và an ninh hạ tầng: Sử dụng Security Groups và các công cụ quản lý mạng để bảo vệ tài nguyên AWS.

## AWS Security hub là gì?
AWS Security Hub giúp tổng hợp, sắp xếp và ưu tiên các cảnh báo bảo mật từ nhiều dịch vụ AWS cũng như các công cụ bên thứ ba. Nó cung cấp một điểm truy cập thống nhất để giám sát trạng thái bảo mật, phát hiện các lỗ hổng và sự không tuân thủ, đồng thời hỗ trợ tự động hóa phản ứng khắc phục.

**Feature**  
- Bảng điều khiển tập trung: Hiển thị tổng quan toàn bộ các phát hiện bảo mật từ dịch vụ GuardDuty, AWS Config, Inspector, Macie,... giúp quan sát toàn cảnh bảo mật trên nhiều tài khoản và vùng.
- Tự động đánh giá bảo mật: Thực hiện các kiểm tra tự động liên tục để phát hiện cấu hình sai và lỗ hổng theo các tiêu chuẩn như CIS, PCI DSS, NIST,....
- Hợp nhất và ưu tiên cảnh báo: Kết hợp các phát hiện bảo mật thành một định dạng chuẩn, tăng cường ngữ cảnh để ưu tiên các mối đe dọa quan trọng nhất.
- Phân tích đường tấn công: Hiển thị cách kẻ tấn công có thể lợi dụng nhiều lỗ hổng liên kết để tấn công các tài nguyên quan trọng, giúp ưu tiên biện pháp phòng vệ.
- Quản lý đa tài khoản và đa vùng: Hỗ trợ hợp nhất dữ liệu bảo mật từ nhiều tài khoản và vùng địa lý khác nhau để quản lý tập trung.
- Tự động hóa phản ứng: Tích hợp với AWS EventBridge để tự động gửi cảnh báo tới hệ thống ticket hoặc thực hiện hành động khắc phục tự động.
- Phân tích nâng cao với OCSF: Sử dụng Open Cybersecurity Schema Framework để giúp phân tích và tương tác với các công cụ bảo mật một cách chuẩn hóa.

**Use cases**  
- Quản lý posture bảo mật toàn diện cho môi trường AWS đa tài khoản, đa vùng.
- Phát hiện và ưu tiên xử lý các lỗ hổng cấu hình, rủi ro bảo mật và sự không tuân thủ.
- Tự động hóa công tác phản ứng và khắc phục sự cố bảo mật.
- Giúp các tổ chức tuân thủ các chuẩn bảo mật ngành như PCI DSS, CIS, SOC2,...
- Tăng cường khả năng phân tích mối liên kết các sự cố để hiểu rõ các chuỗi tấn công phức tạp.

## AWS Transfer Family là gì?
AWS Transfer Family là dịch vụ quản lý truyền file bảo mật và có khả năng mở rộng cao của AWS, cho phép truyền file vào và ra khỏi các dịch vụ lưu trữ đám mây của AWS như Amazon S3 và Amazon EFS. Dịch vụ này hỗ trợ nhiều giao thức truyền file phổ biến bao gồm:
- SFTP (Secure File Transfer Protocol)
- FTPS (File Transfer Protocol Secure)
- FTP (File Transfer Protocol)
- AS2 (Applicability Statement 2)
- Truyền file qua trình duyệt web

AWS Transfer Family giúp khách hàng dễ dàng di chuyển, tự động hóa và giám sát các luồng công việc truyền file mà không cần phải vận hành hay quản lý hạ tầng máy chủ truyền file. Người dùng có thể sử dụng dịch vụ để bảo toàn các cấu hình, chính sách xác thực và tải công việc truyền file lên AWS mà không làm thay đổi trải nghiệm của người dùng cuối hoặc đối tác.

## AWS Step Functions là gì?
AWS Step Functions là dịch vụ điều phối quy trình làm việc (workflow orchestration) trên đám mây do AWS cung cấp. Nó cho phép xây dựng và quản lý các workflow gồm nhiều bước với logic phức tạp, giúp tự động hóa và điều phối các thành phần hoặc dịch vụ khác nhau trong ứng dụng phân tán một cách trực quan và tin cậy.

Step Functions giúp nhà phát triển nối các bước trong quy trình xử lý lại với nhau theo thứ tự mong muốn, với khả năng chạy tuần tự hoặc song song, xử lý điều kiện và retry tự động khi lỗi xảy ra. Các bước trong workflow có thể là gọi hàm Lambda, truy vấn cơ sở dữ liệu DynamoDB, gửi thông báo qua SNS, hoặc tương tác với nhiều dịch vụ khác của AWS.

**Feature**  
- Giao diện đồ họa kéo thả trực quan để thiết kế workflow.
- Hỗ trợ các trạng thái như Task, Choice (rẽ nhánh), Parallel, Wait, Succeed, Fail.
- Quản lý trạng thái, theo dõi tiến trình và log chi tiết các bước.
- Tích hợp sâu với dịch vụ Lambda, S3, DynamoDB, SNS, SQS,...
- Retry tự động và xử lý lỗi thông minh.
- Quản lý trạng thái ứng dụng, giúp ứng dụng tiếp tục lại bước dở khi lỗi hoặc cấu trúc mạng gián đoạn.
- Trả phí dựa trên số lượt chuyển đổi giữa các bước (state transitions).

**Usecase** 
- Tự động hóa quy trình phê duyệt, xử lý đơn hàng.
- Quản lý pipeline dữ liệu, xử lý luồng công việc ETL.
- Xây dựng ứng dụng microservices phối hợp logic phức tạp.
- Tích hợp và điều phối các dịch vụ AWS trong các ứng dụng serverless.
- Tạo workflow tự động chạy song song hoặc theo điều kiện trên nền tảng đám mây.

**AWS Step Functions Map**  
AWS Step Functions Map là một kiểu trạng thái (state) trong AWS Step Functions cho phép lặp lại một bước hoặc một chuỗi các bước trong workflow với số lần hoặc tập hợp dữ liệu đầu vào động, thường được dùng để xử lý hàng loạt các mục (items) song song hoặc tuần tự.
- Chọn Inline Map khi quy mô dữ liệu nhỏ, số vòng lặp và kích thước payload trong giới hạn, cần theo dõi lịch sử đầy đủ trong một workflow duy nhất.
- Chọn Distributed Map khi cần xử lý hàng triệu mục, dữ liệu lớn trên S3, hoặc khi cần khả năng chạy song song cực lớn và tránh giới hạn lịch sử workflow.


## Lambda là gì?
AWS Lambda là dịch vụ điện toán không máy chủ (serverless) cho phép chạy mã nguồn (code) một cách tự động theo sự kiện (event-driven) mà không cần người dùng phải quản lý hạ tầng máy chủ. Người dùng chỉ cần phát triển đoạn mã (function), AWS Lambda sẽ tự động cung cấp tài nguyên để thực thi khi có yêu cầu.

AWS Lambda dựa trên mô hình Function-as-a-Service (FaaS). Mỗi hàm Lambda sẽ chạy trong một container riêng biệt được AWS tạo và quản lý. Lambda có thể kích hoạt chạy bởi hơn 200 sự kiện dịch vụ AWS hoặc invoke trực tiếp qua API. Người dùng chỉ trả tiền theo thời gian chạy hàm thực tế.

**Feature**  
- Tự động mở rộng (auto-scaling) dựa theo lượng sự kiện hoặc request đến.
- Hỗ trợ nhiều ngôn ngữ lập trình phổ biến như Node.js, Python, Java, C#, Go, Ruby, PowerShell.
    - Tự động mở rộng (Autoscaling): Lambda tự động tạo và chạy nhiều bản sao hàm (function instance) đồng thời khi có nhiều sự kiện kích hoạt, giúp xử lý hàng nghìn hoặc hàng triệu yêu cầu cùng lúc mà không cần cấu hình thủ công. Khi tải giảm, Lambda cũng tự động giảm số bản sao chạy, giúp tiết kiệm tài nguyên và chi phí.
    - Xử lý theo sự kiện (Event-driven): Lambda được kích hoạt bởi hơn 200 dịch vụ AWS như S3, DynamoDB, Kinesis, SNS, CloudWatch,... hoặc gọi trực tiếp qua API để thực thi mã.
    - Thời gian chạy tối đa: Hiện là 15 phút cho một phiên bản hàm (đã được tăng từ 5 phút trước kia).
    - Kết nối dễ dàng với các dịch vụ AWS khác: Ví dụ kết hợp RDS Proxy để quản lý kết nối với cơ sở dữ liệu quan hệ.
    - Xử lý song song với hiệu suất cao: Có thể xử lý nhiều event cùng lúc mà không bị bottleneck.
    - Quản lý phiên bản và giai đoạn triển khai: Hỗ trợ triển khai theo phiên bản, phân bổ lưu lượng theo tỉ lệ để thử nghiệm (canary deployment).
    - Hỗ trợ chạy lệnh theo lịch (cron jobs): Kết hợp với Amazon EventBridge để chạy các tác vụ định kỳ.
    - Tương thích ứng dụng IoT, backend mobile, xử lý dữ liệu streaming: Rất hữu ích trong các kịch bản cần xử lý sự kiện nhanh và không trạng thái.
- Không cần quản lý server hay cấu hình hạ tầng, AWS lo toàn bộ vận hành.
- Xử lý song song nhiều phiên bản lambda cùng lúc.
- Thời gian chạy nhanh, tích hợp dễ dàng với các dịch vụ AWS như S3, DynamoDB, API Gateway, CloudWatch, SNS,...
- Quản lý phiên bản và alias hàm để cập nhật linh hoạt.
- Hỗ trợ trigger từ nhiều nguồn sự kiện và tự động retry khi lỗi.
- Giới hạn thời gian chạy tối đa 15 phút, bộ nhớ từ 128MB đến 10GB.

**Usecase** 
- Xử lý backend cho ứng dụng web/mobile dạng serverless.
- Tự động xử lý ảnh, video, tài liệu khi tải lên S3.
- Thực thi các workflow event-driven, tự động hóa quy trình.
- Xử lý log, phân tích dữ liệu real-time.
- Tích hợp trả lời API với AWS API Gateway.
- Quản lý IoT, xử lý sự kiện từ cảm biến.
- Backend cho microservices nhỏ và nhẹ.

**Các loại Concurrency trong Lambda**  
| Loại Concurrency        | Đặc điểm                                                                                   | Use Case điển hình                                                          |
|------------------------|-------------------------------------------------------------------------------------------|---------------------------------------------------------------------------|
| **Unreserved Concurrency** | - Mặc định, Lambda tự động phân bổ concurrency dùng chung trong vùng AWS, giới hạn account mặc định là 1000 phiên đồng thời tổng tất cả hàm. <br> - Các hàm không đặt concurrency riêng sẽ dùng nguồn này chia sẻ với hàm khác. <br> - Có thể bị giới hạn hoặc throttle nếu vượt quota account. | - Ứng dụng không cần đảm bảo concurrency cố định. <br> - Ưu tiên tiết kiệm chi phí, không cần ưu tiên tài nguyên. |
| **Reserved Concurrency** | - Dành riêng một số lượng concurrency cụ thể cho hàm, đảm bảo hàm đó có số concurrency tối đa. <br> - Giới hạn concurrency không vượt quá số đã đặt. <br> - Dùng để đảm bảo tài nguyên cho các hàm quan trọng, tránh bị throttle do ảnh hưởng hàm khác. <br> - Không giới hạn chi phí. <br> - Có thể đặt concurrency = 0 để tạm thời khóa hàm. | - Hàm quan trọng cần độ ổn định cao. <br> - Hạn chế ảnh hưởng tài nguyên khi traffic tăng đột biến. <br> - Giới hạn truy cập xuống dịch vụ hạ tầng như cơ sở dữ liệu. |
| **Provisioned Concurrency** | - Khởi tạo trước số lượng môi trường thực thi sẵn sàng, giảm thiểu cold start tối đa. <br> - Tăng tốc độ đáp ứng hàm, phù hợp ứng dụng latency thấp cần phản hồi nhanh. <br> - Tính phí thêm cho tài nguyên provisioned. <br> - Phù hợp workloads có mô hình traffic ổn định, predictable. <br> - Kết hợp với auto-scaling để điều chỉnh số lượng provisioned theo nhu cầu. | - Ứng dụng web/mobile có yêu cầu thời gian phản hồi thấp. <br> - Backend API, microservices latency-sensitive. <br> - Quy trình real-time, xử lý sự kiện đòi hỏi độ trễ thấp. <br> - Các hàm xử lý theo giờ cao điểm hoặc traffic ổn định. |


## AWS Outposts là gì?
AWS Outposts là một dịch vụ đám mây lai do AWS quản lý toàn phần, cho phép doanh nghiệp triển khai phần cứng và dịch vụ AWS ngay tại chỗ (on-premises), trong trung tâm dữ liệu riêng hoặc vị trí biên. Với AWS Outposts, doanh nghiệp có thể sử dụng các dịch vụ, API, và công cụ của AWS giống như trên đám mây công cộng, nhưng chạy trên phần cứng đặt tại địa phương nhằm đáp ứng các nhu cầu về độ trễ thấp, xử lý dữ liệu cục bộ, lưu trữ dữ liệu tại chỗ hoặc tuân thủ quy định riêng của quốc gia.

AWS Outposts cung cấp trải nghiệm đám mây nhất quán giữa on-premises và cloud, bằng cách mở rộng các dịch vụ điện toán, lưu trữ, mạng và cơ sở dữ liệu của AWS đến gần với nơi dữ liệu và ứng dụng của doanh nghiệp vận hành. Các doanh nghiệp dùng AWS Outposts có thể chạy các ứng dụng cần truy cập dữ liệu nhanh, yêu cầu độ trễ thấp hoặc cần giữ dữ liệu cục bộ, đồng thời dễ dàng mở rộng hoặc liên thông với các dịch vụ AWS trong các vùng (region) AWS.

Tóm lại, AWS Outposts là giải pháp hybrid cloud của AWS, kết hợp sức mạnh của đám mây AWS với hạ tầng on-premises, giúp doanh nghiệp tận dụng linh hoạt công nghệ đám mây trong khi giữ được kiểm soát tại chỗ.

## Amazon Comprehend là gì?
Amazon Comprehend là dịch vụ xử lý ngôn ngữ tự nhiên (NLP) sử dụng công nghệ máy học để khám phá thông tin chuyên sâu từ dữ liệu phi cấu trúc và văn bản trong các tài liệu như email, đánh giá sản phẩm, mạng xã hội, và các tài liệu văn bản khác. Dịch vụ này giúp trích xuất cụm từ khóa, phát hiện thông tin nhận dạng cá nhân (PII), xác định ngôn ngữ, phân tích cảm xúc, và phân tích cú pháp. Amazon Comprehend cũng cho phép phân loại văn bản, xây dựng mô hình phân loại tùy chỉnh mà không cần kiến thức chuyên sâu về máy học, đồng thời tích hợp dễ dàng với các dịch vụ AWS khác để xử lý quy mô lớn dữ liệu văn bản.

Một điểm mạnh của Amazon Comprehend là khả năng phân cụm tài liệu, giúp nhóm các tài liệu tương tự lại với nhau để phân tích và trực quan hóa dữ liệu hiệu quả. Dịch vụ có thể xử lý hàng triệu tài liệu trong thời gian ngắn, rất phù hợp cho các tổ chức cần khai thác thông tin từ lượng lớn dữ liệu văn bản phi cấu trúc.

Tóm lại, Amazon Comprehend là công cụ mạnh mẽ giúp các tổ chức tự động trích xuất và hiểu thông tin giá trị từ văn bản một cách nhanh chóng và hiệu quả, từ đó hỗ trợ ra quyết định và tự động hóa quy trình phân tích dữ liệu văn bản.

**Amazon Comprehend có thể xử lý trực tiếp các file .txt, .pdf, .docx, .doc và các hình ảnh có chứa văn bản; với các file scan hoặc ảnh cần sử dụng Amazon Textract để trích xuất nội dung trước khi phân tích tiếp.**

Ngoài Amazon Comprehend, Textract và SageMaker, AWS còn có nhiều dịch vụ AI và machine learning khác cũng rất phổ biến và có tính năng tương tự hoặc bổ sung như:

- Amazon Rekognition: Dịch vụ phân tích hình ảnh và video, nhận diện khuôn mặt, đối tượng, cảnh, và kiểm duyệt nội dung.
- Amazon Polly: Dịch vụ chuyển văn bản thành giọng nói tự nhiên, hỗ trợ nhiều ngôn ngữ và giọng nói khác nhau.
- Amazon Transcribe: Dịch vụ chuyển giọng nói thành văn bản, hỗ trợ nhận dạng nhiều ngôn ngữ và các trường hợp sử dụng như thuyết trình, cuộc gọi,...
- Amazon Translate: Dịch vụ dịch ngôn ngữ tự động đa ngôn ngữ, giúp dịch nhanh văn bản giữa các ngôn ngữ khác nhau.
- Amazon Lex: Nền tảng xây dựng chatbot và các ứng dụng giao tiếp bằng giọng nói, có khả năng hiểu ngôn ngữ tự nhiên.

## Amazon Textract là gì?
Amazon Textract là một dịch vụ máy học được quản lý bởi AWS, cho phép tự động trích xuất văn bản in, chữ viết tay, phần tử bố cục và dữ liệu từ các tài liệu được quét hoặc hình ảnh. Khác với công nghệ nhận dạng ký tự quang học (OCR) thông thường chỉ nhận dạng ký tự, Amazon Textract có khả năng hiểu và trích xuất dữ liệu có cấu trúc từ biểu mẫu, bảng biểu và các phần tử phức tạp trong tài liệu mà không cần cấu hình thủ công.

Dịch vụ này giúp loại bỏ quy trình trích xuất dữ liệu thủ công và tốn thời gian từ các tài liệu như hóa đơn, biên lai, biểu mẫu tài chính, hồ sơ y tế, và các văn bản giấy tờ khác, giúp tăng hiệu quả và độ chính xác khi xử lý tài liệu. Amazon Textract cũng hỗ trợ tùy chỉnh để đáp ứng các yêu cầu xử lý tài liệu cụ thể của từng doanh nghiệp.

## Amazon SageMaker là gì?
Amazon SageMaker là một dịch vụ của Amazon Web Services (AWS) giúp các nhà phát triển và nhà khoa học dữ liệu xây dựng, huấn luyện, triển khai và giám sát các mô hình học máy (machine learning) trên quy mô lớn. Dịch vụ cung cấp bộ công cụ tích hợp từ tiền xử lý dữ liệu, huấn luyện mô hình đến triển khai và giám sát, hỗ trợ nhiều kiểu mô hình từ học sâu (deep learning), học máy tăng cường (reinforcement learning) đến học máy truyền thống.

SageMaker cung cấp môi trường phát triển tích hợp (IDE), thư viện phổ biến như TensorFlow, PyTorch, MXNet, cùng các công cụ tự động hóa quá trình huấn luyện, tinh chỉnh và vận hành mô hình giúp quá trình phát triển ML trở nên hiệu quả và dễ dàng hơn, kể cả với người không chuyên sâu về ML. Ngoài ra, SageMaker còn bao gồm các tính năng quản lý mô hình, giám sát, AutoML, và hỗ trợ xây dựng các mô hình lớn (foundation models) cùng các công cụ MLops để triển khai và quản lý mô hình liên tục.

