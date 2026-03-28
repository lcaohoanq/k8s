https://kubernetes.io/docs/concepts/storage/persistent-volumes/

- PV: Có 10GB trong Cluster và sẵn sàng để sử dụng
- PVC: Yêu cầu 5GB để sử dụng để tôi có thể sử dụng PV đó
- PV sẽ được gán cho PVC nếu PV có đủ dung lượng và đáp ứng các yêu cầu của PVC
- Nếu PV đã được gán cho một PVC khác, nó sẽ không thể được gán cho PVC mới cho đến khi PV đó được giải phóng hoặc xóa

- **hostPath**: Sử dụng một thư mục trên node để lưu trữ dữ liệu. Không được khuyến khích sử dụng trong môi trường production vì nó không cung cấp tính năng như sao lưu, phục hồi, hoặc di chuyển dữ liệu giữa các node.
- **nfs**: Sử dụng một máy chủ NFS để lưu trữ dữ liệu. Cung cấp khả năng chia sẻ dữ liệu giữa các node và hỗ trợ tính năng như sao lưu và phục hồi.

# Access Modes

- **ReadWriteOnce (RWO)**: Chỉ cho phép một node đọc và ghi dữ liệu tại một thời điểm. Đây là chế độ truy cập phổ biến nhất và được sử dụng rộng rãi trong các ứng dụng đơn lẻ.
- **ReadOnlyMany (ROX)**: Cho phép nhiều node đọc dữ liệu cùng một lúc, nhưng chỉ một node có thể ghi dữ liệu. Thích hợp cho các ứng dụng cần chia sẻ dữ liệu nhưng không cần ghi đồng thời.
- **ReadWriteMany (RWX)**: Cho phép nhiều node đọc và ghi dữ liệu cùng một lúc. Đây là chế độ truy cập mạnh mẽ nhất và thường được sử dụng trong các ứng dụng cần chia sẻ dữ liệu đồng thời giữa nhiều node, như các ứng dụng web hoặc hệ thống quản lý nội dung.
- **ReadWriteOncePod (RWOP)**: Chỉ cho phép một pod đọc và ghi dữ liệu tại một thời điểm. Đây là chế độ truy cập mới được giới thiệu trong Kubernetes 1.22 và cung cấp khả năng kiểm soát truy cập tốt hơn cho các ứng dụng chạy trong các pod.

# Reclaim Policy

- **Retain**: Khi một PVC bị xóa, PV sẽ không bị xóa và dữ liệu vẫn được giữ nguyên. PV sẽ được đánh dấu là "Released" và có thể được gán lại cho một PVC khác nếu cần thiết.
- **Delete**: Khi một PVC bị xóa, PV sẽ bị xóa cùng với dữ liệu. Đây là chế độ mặc định và thường được sử dụng khi bạn muốn tự động dọn dẹp tài nguyên khi không còn cần thiết.
- **Recycle**: Khi một PVC bị xóa, PV sẽ được làm sạch và có thể được gán lại cho một PVC khác. Tuy nhiên, chế độ này đã bị loại bỏ trong Kubernetes 1.16 và không còn được hỗ trợ nữa.

# Phases

- **Available**: PV đã sẵn sàng để được gán cho một PVC.
- **Bound**: PV đã được gán cho một PVC và đang được sử dụng.
- **Released**: PV đã được gán cho một PVC nhưng PVC đó đã bị xóa. PV vẫn giữ nguyên dữ liệu và có thể được gán lại cho một PVC khác nếu cần thiết.
- **Failed**: PV đã gặp lỗi và không thể được sử dụng. PV sẽ không được gán cho bất kỳ PVC nào cho đến khi lỗi được khắc phục hoặc PV được xóa.