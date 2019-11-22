Trước khi tìm hiểu về hai gem `sidekiq` và `resque`, bạn cần hiểu background jobs là gì?

### Background job là gì?

Đúng như tên gọi `background jobs` - "các công việc phía sau", là những công việc hay tác vụ được xử lý ngoài luồng request-response thông thường trong các ứng dụng web. Nếu task mất nhiều thời gian xử lý hoặc việc hiển thị kết quả xử lý ra màn hình không quan trọng thì nên coi nó như một background job để web có thể phản hồi nhanh hơn. Vậy những công việc nào nên sử dụng background jobs? Hãy cân nhắc khi web app của bạn có những chức năng sau: xử lý ảnh, gửi email, đăng bài tới các trang social, các jobs được lập lịch (scheduled jobs).

**Ví dụ**: cho background job có thể là tính toán tiền lương cho 1000 nhân viên. Việc tính toán lương cho 1000 nhân viên có thể mất một khoảng thời gian rất dài, nếu không đặt vào background thì có thể sẽ khiến web page bị chết do server đang bận xử lý việc tính toán.

### Sử dụng background job
Mặc định Rails cung cấp cho ta Active job và built-in queue process, những process trong queue được lưu vào RAM nên nếu server bị shutdown thì những job chưa hoặc đang thực hiện sẽ bị mất, điều này có thể gây ảnh hưởng tiêu cực đến người dùng và dịch vụ của chúng ta. Chính vì vậy chúng ta nên sử dụng các 3rd-party adapter như Sidekiq, DelayJob, Rescue ... Có nhiều cách để sử dụng background job trong Rails, phổ biến nhất vẫn là Sidekiq, Delay Job và Rescue sử dụng Redis để lưu các queue.

Ở bài viết này mình sẽ giới thiệu với các bạn về Sidekiq, còn Rescue mình sẽ giới thiệu ở bài sau và so sánh điểm khác nhau giữa 2 gem này.

### Giới thiệu về Sidekiq
* Sidekiq là một full-featured background processing framework cho Ruby. Nó là giải pháp đơn giản và hiệu quả nhất tích hợp với các ứng dụng Rails cần yêu cầu cao về performance.

* Sidekiq sử dụng các luống thread để thực hiện nhiều công việc cùng lúc trong cùng một tiến trình xử lý (đa luồng) và Redis để xử lý nhiều jobs đồng thời. Đây cũng là điểm khác biệt giữa Sidekiq và các backgroud jobs khác.

* Redis được sử dụng để lưu trữ các jobs. Mặc định sidekiq kết nối với Redis server bằng địa chỉ localhost:6379 trong môi trường development.

### Cách cài đặt và sử dụng cơ bản.
1. Thêm sidekiq tới Gemfile:
```
gem 'sidekiq'
```

2. Tạo một worker trong app/workers để xử lý công việc không đồng bộ:

```
class HardWorker
  include Sidekiq::Worker

  def perform(name, count)
    # do something
  end
end
```
Các đối số phương thức thực hiện của bạn phải đơn giản, các kiểu cơ bản như Chuỗi, số nguyên, boolean được hỗ trợ bằng JSON. Các đối tượng Ruby phức tạp nó sẽ không hoạt động.

3. Tạo một công việc được xử lý không đồng bộ:
```
HardWorker.perform_async('bob', 5)
```
Lưu ý rằng `perform` là một instance method, trong khi `perform_async` được gọi là trên lớp.

Bạn cũng có thể tạo một công việc sẽ được xử lý trong tương lai:

```
HardWorker.perform_in(5.minutes, 'bob', 5)
HardWorker.perform_at(5.minutes.from_now, 'bob', 5)
```

4. Chạy sidekiq server
```
bundle exec sidekiq
```
### Cơ chế - Cấu trúc
_Sidekiq gồm 3 phần chính là Client, Server và Redis._

1. Client

Có nhiệm vụ tạo jobs và hàng đợi. Ví dụ 2 cách để tạo jobs trong ứng dụng của bạn:
```
MyWorker.perform_async(1, 2, 3)
Sidekiq::Client.push('class' => MyWorker, 'args' => [1, 2, 3])  # Lower-level generic API
```
Hai phương thức này tương đương nhau và tạo một Hash - thông tin job, sau đó serializer Hash đó thành một chuối JSON và đẩy chuỗi đó vào hàng đợi của Redis. (Một jobs được đẩy vào Redis cò format như thế nào? Các bạn có thể tham khảo tại https://github.com/mperham/sidekiq/wiki/Job-Format)

Lưu ý: Các tham số của worker phải là kiểu dữ liệu JSON đơn giản như number, string, boolean, array, hash. Các object phức tạp của Ruby như Date, Time, các model trong ActiveRecord sẽ không dược serialize một cách chính xác được.

2. Redis

Redis cung cấp lưu trữ dữ liệu cho Sidekiq. Nó chứa tất cả dữ liệu jobs cùng với thời gian chạy và dữ liệu lịch sử để cung cấp thông tin cho giao diện người dùng web của Sidekiq.

3. Server

Server chịu trách nghiệm lấy jobs từ hàng đợi trong Redis để xử lý.

Sử dụng lệnh BRPOP của Redis để lấy jobs: khi có job trong queue thì lấy, queue rỗng sẽ đợi đến khi có job thì lấy tiếp. (https://redis.io/commands/brpop)

Server sẽ khởi động worker và gọi tới method perform với các tham số được truyền tới.

### Các cài đặt nâng cao
File config/sidekiq.yml

Queue: mặc định Sidekiq sử dụng một hàng đợi duy nhất cho việc xử lý các jobs tên là default => có thể tùy chỉnh để dùng nhiều hàng đợi với các mức ưu tiên khác nhau.

Một số hàng đợi có sẵn của Sidekiq:
* Scheduled: Hàng đợi này gồm các jobs lập lịch được xếp theo thứ tự thời gian.
* Retry: Khi một job gặp lỗi, Sidekiq sẽ chuyển job này về hàng đợi Retry.
* Dead: Hàng đợi này gồm các jobs được coi như đã "chết". Sidekiq sẽ không retry job nào trong hàng đợi này.

Workers: có thể coi worker là một luồng đang xử lý các jobs. Có thể tùy chỉnh các option về queue, retry, backtrace cho một worker.

Xử lý đồng thời: mặc định một tiến trình của Sidekiq tạo 25 luồng.

### Scheduled jobs

Sidekiq cho phép bạn sắp xếp thời gian khi một công việc sẽ được thực hiện. Bạn có thể sử dụng `perform_in(interval, *args)` hoặc `perform_at(timestamp, *args)` chứ không phải sử dụng `perform_async(*args)`

```
MyWorker.perform_in(3.hours, 'mike', 1)
MyWorker.perform_at(3.hours.from_now, 'mike', 1)
```

Điều này rất hữu ích, ví dụ nếu bạn muốn gửi cho người dùng một email 3 giờ sau khi họ đăng ký. Các công việc được lên kế hoạch trong quá khứ được yêu cầu thực hiện ngay lập tức.

Mặc định sidekiq scheduler sẽ kiểm trả các scheduled jobs cách 15s một lần => có thể tùy chỉnh.

**Logic chi tiết:**
* Có một hàng đợi scheduled queue gồm các scheduled job trong Redis
* Job tiếp theo được lấy ra là job có thời điểm thực thi <= thời gian hiện tại
* Lấy job khỏi scheduled queue và đẩy vào queue đang làm việc hiện tại
* Khi khởi động một Sidekiq process sẽ tạo ra một luồng có Poller thực hiện việc kiểm tra scheduled queue của Redis sau khoảng 15s để lấy ra scheduled job cần thực thi (scheduled job này sẽ được đẩy vào working queue hiện tại)

### Cơ chế cách lấy jobs

