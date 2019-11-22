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
### Cấu trúc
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

1. Đẩy và lấy jobs từ Redis
Cơ chế đẩy và lấy job khỏi queue của Sidekiq là sử dụng các lệnh của Redis.

**Lấy job từ hàng đợi:**

Cơ chế: Sidekiq sử dụng lệnh BRPOP của Redis - khi có job trong queue thì lấy, queue rỗng sẽ đợi đến khi có job thì lấy tiếp. (https://redis.io/commands/brpop)

=> Một job sau khi lấy ra theo cách này sẽ không còn xuất hiện trong Redis nữa.

=> Nếu job này đang được xử lý mà worker bị crash, job đang in-process này cũng sẽ bị crash và mất vĩnh viễn.

Giải pháp: không xóa job khỏi Redis cho tới khi nó được thực thi trọn vẹn.

=> Khi Sidekiq được khởi động lại nó sẽ đẩy lại các job chưa finish vào Redis

=> Giải pháp này không đảm bảo nếu có lỗi kết nối xảy ra giữa redis server Việc lấy jobs được một luồng gọi là Processor (lib/sidekiq/processor.rb) chịu trách nhiệm: lấy job khỏi redis và chạy job đó (khởi tạo worker, chạy method perform) Nếu có lỗi xảy ra với Processor, nó sẽ gọi tới Manager (lib/sidekiq/manager.rb). Manager quản lý vòng đời/trạng thái của Processor)

**Về Manager:**

Quản lý vòng đời của processor. Chịu trách nhiệm:
* Khởi động các processor
* Processor crash => Manager sẽ chịu trách nhiệm với các job gặp lỗi, thay thế processor bị crash bằng một processor mới.
* Tắt các processor không hoạt động trong thời gian dài
* Tắt các processor khi processor đó hết thời gian hoạt động.
* Hard shutdown của Manager
* Terminate các workers khi timeout (kể cả khi worker đó vẫn đang chạy)
* Đẩy lại job vào queue trong Redis. (sử dụng bulk_requeue của fetch.rb)

Một giải pháp khác cho vấn đề đẩy lại jobs vào Redis khi Sidekiq crash: Sử dụng Super Fetch trong phiên bản Sidekiq Pro

* Cơ chế này sử dụng command RPOPLPUSH của Redis
* RPOPLPUSH sẽ thực hiện việc pop và push các phần tử trong hàng đợi một cách nguyên tố (thao tác phải được thực hiện trọn vẹn hoặc không thực hiện gì - đọc thêm về command RPOPLPUSH ở https://redis.io/commands/rpoplpush)
* Khi sidekiq crash thì các jobs đang thực thi sẽ bị đẩy vào một hàng đợi là orphaned working queue
* Khi Sidekiq khởi động lại sẽ thực hiện việc tìm kiếm các orphan jobs này bằng cách quét cả Redis database và đẩy lại các jobs đó vào working queue.

2. Xử lý các signals hay vấn đề tắt Sidekiq Server:
Sidekiq có phản hồi với những unix signals - các tín hiệu không đồng bộ được gửi đến tiến trình hoặc luồng để ngắt/thông báo một sự kiện gì đó

Các signals trong unix/linux: https://en.wikibooks.org/wiki/Guide_to_Unix/Commands/Process_Management/Kill
Sidekiq phản hồi với các signal: TTIN, TSTP, USR2, TERM

Các signals sidekiq phản hồi:
* TTIN: hiển thị lịch sử của tất cả luồng đang hoạt động trong logfile => debug
* TSTP (ở các phiên bản sidekiq cũ hơn 5.0 là USR1): Khi nhận tín hiệu Sidekiq sẽ dừng lấy job mới nhưng vẫn tiếp tục xử lý các jobs hiện tại. (lưu ý là Sidekiq sẽ không tắt, chỉ dừng việc lấy job mới thôi)
* USR2: mở lại các file logs đã bị xử lý sau quá trình xoay vòng (logrotate)
* TERM: Sidekiq ngừng nhận jobs và tự tắt sau một khoảng thời gian. Worker nào chưa hoàn thành jobs cũng sẽ bị tắt và các jobs được đẩy lại vào Redis. VD: kill -TERM: gửi một TERM signal để ngừng xử lý jobs mới và sẽ tắt sidekiq sau một khoảng thời gian. trong đó kill là một command có sẵn của unix dùng để gửi signals tới các tiến trình.

Sidekiqctl: hỗ trợ việc tắt Sidekiq server bằng cách gửi đi signal TERM hoặc TSTP để shutdown Sidekiq và sau đó kiểm tra xem server đã được tắt hẳn chưa bằng lệnh kill -9 (lệnh này generate ra signal SIGKILL)

Để thực hiện finish process ta có thể thực hiện một trong những lệnh dưới đây để thực hiện:
* TERM : kill -TERM <server_pid>
* TERM thực hiện việc tắt hẳn process và đẩy những job chưa hoàng thành lại redis. Worker nào chưa thực hiện xong thì sẽ phải dừng lại. Sidekiq sẽ ngừng xử lý công việc. Thời gian để kết thúc của TERM là 8s.
* Sidekiqctl: sidekiqctl stop ~/tmp/sidekiq.pid
* Thời gian để kết thúc việc dừng process của sidekiqctl mặc định là 10s. Sau thời gian job finish, nó sẽ kiểm tra lại xem server có còn chạy hay không. Ngoài ra ta có thể thực hiện bằng tay sử dụng nút dừng trên UI để khởi động lại process.

3. Về Delayed Extensions:
Đây là một tính năng giúp việc gọi các method không đồng bộ dễ dàng hơn của Sidekiq

Mặc định tính năng này bị vô hiệu hóa từ Sidekiq 5 trở đi => khởi động lại bằng `Sidekiq::Extensions.enable_delay!`

Sử dụng với ActionMailer: `delay`,`delay_for(interval)`, `delay_until(time)`

Tránh việc truyền cả instance objects trong trường hợp này mà chỉ truyền object id

Sử dụng với các model của ActiveRecord: delay, delay_for(interval), delay_until(time)

Không dùng các method này với các object instance vì nó sẽ lưu lại trạng thái object trong Redis.

Sử dụng với methods của các Class: MyClass.delay.some_method(1, 'bob', true)

Nhược điểm của tính năng này:
* Sử dụng YAML để serialize các biến => dữ liệu của các jobs có thể trở nên rất lớn nếu truyền vào các object phức tạp của Ruby (date, time)
* Tạo thêm methods trong Class.

4. Sử dụng cùng Active Job trong Rails

ActiveJob là một interface để tương tác với các jobs runner (Delayed Job hoặc Resque hoặc Sidekiq).

Các options tùy chỉnh của Sidekiq không thể tùy biến thông qua ActiveJob.

Cấu hình ActiveJob với Sidekiq: config.active_job.queue_adapter = :sidekiq

Sử dụng rails g tạo job:rails generate job Example => tạo một job mới trong folder app/jobs/example_job.rb

Thêm job vào hàng đợi:ExampleJob.perform_later args

ActiveJob không hỗ trợ đầy đủ các tính năng retry của Sidekiq

ActionMailer: có thêm method deliver_later để gửi email không đồng bộ (coi việc gửi email là một background job) khi sử dụng ActiveJob cùng Sidekiq.

Các Mailers sẽ được đẩy vào hàng đợi mailers

ActiveJob có thể serialize các instance của activerecord với Global ID sau đó các instance sẽ được deserialize lại: UserMailer.welcome_email(@user).deliver_later

GlobalID: cho phép serialize đầy đủ các object của ActiveRecord như một tham số trong method perform. (chú ý giữa việc Sidekiq phải sử dụng object ID) => Nếu một record của ActiveRecord object bị xóa sau khi đã được đưa vào hàng đợi nhưng trước khi được xử lý bằng methodperform thì sao? => ActiveJob sẽ raise một exception trong quá trình deserialize instance object đó.

ActiveJob sử dụng Job ID riêng không liên quan gì tới Sidekiq. Nếu muốn sử dụng Job ID của Sidekiq thì có thể sử dụng method provider_job_id

5. Xử lý các jobs lỗi:
Nếu job có lỗi sau khoảng 25 lần retry (có thể tùy chỉnh) thì Sidekiq sẽ dừng và đẩy job đó vào hàng đợi Dead Job. Job này sẽ không được retry thêm lần nào nữa.

Nếu muốn retry lại job này phải thực hiện thủ công qua Web UI của Sidekiq.
Sau 6 tháng nếu job này không được xử lý thì Sidekiq sẽ xóa job.

### Tài liệu tham khảo
https://github.com/mperham/sidekiq/wiki

https://redis.io/documentation

https://blog.iron.io/every-web-application-needs-background/

