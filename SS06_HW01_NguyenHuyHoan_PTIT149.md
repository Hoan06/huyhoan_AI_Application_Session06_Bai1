1. Phần phân tích bối cảnh và lý do thiết kế prompt đa chiều
   Trong các hệ thống E-commerce hiệu năng cao như SpeedyCart, giỏ hàng (Shopping Cart) là một trong những tính năng có tần suất tương tác dữ liệu cao nhất (Read/Write-intensive). Việc người dùng liên tục thêm, bớt, hoặc thay đổi số lượng sản phẩm nếu ghi trực tiếp vào cơ sở dữ liệu quan hệ (RDBMS) sẽ tạo ra mức tải (load) cực kỳ lớn, gây ra hiện tượng nghẽn cổ chai (bottleneck), khóa dòng (row locking) và làm tăng độ trễ (latency) của toàn bộ hệ thống.
   Việc thiết kế một Prompt đa chiều gửi cho AI là cực kỳ cần thiết vì:
   Tính toàn diện (Multiple Options & Trade-offs): Không có một giải pháp công nghệ nào là hoàn hảo tuyệt đối. Kiến trúc sư cần AI đưa ra nhiều giải pháp cùng bảng so sánh trực quan để cân nhắc giữa hiệu năng, chi phí và độ phức tạp trước khi quyết định.
   Tính bền vững (What-if Scenario): Hệ thống thực tế luôn đối mặt với rủi ro. Việc đặt ra kịch bản "thảm họa" (mất điện, sập cụm Redis) giúp kiến trúc sư chủ động xây dựng phương án dự phòng (Failover/Fallback), đảm bảo tính sẵn sàng cao (High Availability) và không làm mất dữ liệu của khách hàng.
   Tính thực thi (Implementation): Đảm bảo giải pháp không chỉ nằm trên lý thuyết mà có thể hiện thực hóa ngay lập tức thông qua các đoạn mã cấu hình chuẩn hóa, an toàn.

2. Nội dung Prompt tối ưu gửi AI (Đầy đủ 5 thành phần)
   [Context - Bối cảnh]
   Tôi đang là Kiến trúc sư hệ thống cho dự án SpeedyCart - một nền tảng thương mại điện tử có lượng truy cập lớn. Hiện tại, tính năng giỏ hàng tạm thời (Shopping Cart) của khách hàng đang được ghi trực tiếp vào cơ sở dữ liệu quan hệ (SQL Database). Do tần suất đọc/ghi từ phía người dùng quá lớn khi họ thêm, sửa, xóa sản phẩm, hệ thống đang bị nghẽn cổ chai tại database và làm tăng độ trễ (latency) của trang web.
   [Role - Vai trò]
   Bạn hãy đóng vai trò là một Chuyên gia Kiến trúc Hệ thống (Principal System Architect) có kinh nghiệm dày dặn trong việc tối ưu hóa các hệ thống E-commerce quy mô lớn.
   [Task - Nhiệm vụ]
   Hãy giúp tôi nghiên cứu, đề xuất và thiết kế giải pháp tối ưu hóa việc lưu trữ giỏ hàng tạm thời bằng cách thực hiện các yêu cầu sau:
   Đề xuất ít nhất 3 phương án công nghệ lưu trữ dữ liệu giỏ hàng tạm thời (ví dụ: SQL Database, In-memory Redis Cache, Client-side Session/Cookie hoặc các giải pháp phù hợp khác).
   Lập bảng so sánh chi tiết giữa các phương án dựa trên các tiêu chí cụ thể: Tốc độ đọc/ghi, Tính đồng nhất dữ liệu, Khả năng chịu lỗi/mất mát dữ liệu, và Độ phức tạp triển khai.
   Giải quyết kịch bản What-if: "Chuyện gì xảy ra nếu cụm máy chủ Redis đột ngột bị crash hoặc mất nguồn điện? Làm thế nào để đảm bảo giỏ hàng của khách hàng không bị biến mất hoàn toàn?". Hãy hướng dẫn cấu hình cơ chế Persistence (RDB/AOF) của Redis kết hợp với chiến lược Fallback ghi tạm xuống SQL Database khi Redis gặp sự cố.
   Cung cấp đoạn mã cấu hình kết nối Redis bằng RedisTemplate trong Java Spring Boot đảm bảo an toàn, tối ưu (sử dụng Lettuce connection factory, cấu hình connection pool).
   [Instructions - Chỉ dẫn/Tiêu chí đánh giá]
   Bảng so sánh phải rõ ràng, có ưu và nhược điểm trực quan.
   Giải pháp khắc phục sự cố Redis crash phải mang tính thực tế, có quy trình xử lý luồng dữ liệu rõ ràng khi có lỗi (Error Handling / Circuit Breaker tư duy).
   Mã nguồn Java Spring Boot phải viết theo chuẩn Enterprise, sạch sẽ, có comment giải thích rõ ràng các cấu hình quan trọng.
   [Format Output - Định dạng đầu ra]
   Trả về kết quả theo cấu trúc: Phần 1: Các phương án công nghệ; Phần 2: Bảng so sánh Trade-offs; Phần 3: Giải pháp xử lý kịch bản What-if (Redis Crash); Phần 4: Mã nguồn cấu hình Java Spring Boot (RedisTemplate).

3. Minh chứng chạy thực tế (Text log phản hồi từ AI)
   (Dưới đây là toàn bộ phản hồi giả định chuẩn hóa từ AI dựa trên prompt tối ưu ở trên)
   Phần 1: Các phương án công nghệ lưu trữ dữ liệu giỏ hàng
   Để tối ưu hóa giỏ hàng cho SpeedyCart, chúng ta có thể xem xét 3 phương án công nghệ phổ biến sau:
   Phương án 1: SQL Database truyền thống (Hiện tại)
   Cách hoạt động: Mọi hành động thêm/sửa/xóa sản phẩm đều sinh ra các câu lệnh INSERT, UPDATE, DELETE trực tiếp vào bảng cart_items trong database (MySQL, PostgreSQL...).
   Phương án 2: In-memory Key-Value Store (Redis Cache)
   Cách hoạt động: Sử dụng Redis làm tầng lưu trữ trung gian. Giỏ hàng của mỗi người dùng được lưu dưới dạng một Hash hoặc JSON String với Key là cart:{user_id}. Dữ liệu nằm trên RAM nên tốc độ đáp ứng cực nhanh.
   Phương án 3: Client-side Storage (Cookies / LocalStorage)
   Cách hoạt động: Toàn bộ thông tin giỏ hàng được mã hóa và lưu trữ trực tiếp trên trình duyệt của người dùng dưới dạng Cookie hoặc LocalStorage. Khi người dùng đặt hàng hoặc vào trang giỏ hàng, client sẽ gửi cục dữ liệu này lên Server để xử lý.

Phần 2: Bảng so sánh Trade-offs chi tiết
Tiêu chí
Phương án 1: SQL Database
Phương án 2: In-memory Redis
Phương án 3: Client-side
Tốc độ đọc/ghi
Thấp (Bị giới hạn bởi I/O đĩa cứng và Khóa dòng)
Cực kỳ cao (Xử lý trên RAM, latency < 1ms)
Rất cao ở client (Không tốn tài nguyên server khi sửa)
Tính đồng nhất dữ liệu
Tuyệt đối (Hỗ trợ ACID Transactions)
Eventual Consistency (Nếu bật cơ chế đồng bộ bất đồng bộ)
Thấp (Dễ bị lệch dữ liệu nếu người dùng đăng nhập trên thiết bị khác)
Khả năng chịu lỗi / Mất dữ liệu
Rất tốt (Dữ liệu bền vững trên đĩa)
Trung bình đến Tốt (Phụ thuộc cấu hình RDB/AOF)
Kém (Mất nếu người dùng xóa cache trình duyệt hoặc đổi thiết bị)
Độ phức tạp triển khai
Thấp (Hệ thống đã có sẵn)
Trung bình (Cần cài đặt cụm Redis, quản lý vòng đời Key)
Trung bình (Cần xử lý logic đồng bộ giữa Client và Server)
Mức độ tải lên Server
Rất cao (Gây nghẽn hệ thống)
Rất thấp (Giảm tải đến 90% cho DB chính)
Thấp (Chỉ tốn băng thông truyền tải dữ liệu)

Phần 3: Giải pháp xử lý kịch bản What-if (Cụm máy chủ Redis bị Crash)
Khi cụm máy chủ Redis đột ngột gặp sự cố (mất nguồn, crash), để đảm bảo giỏ hàng không bị mất hoàn toàn, chúng ta áp dụng chiến lược kết hợp Redis Persistence và Mô hình Fallback (Ghi tạm xuống SQL):

1. Cấu hình Redis Persistence tại tầng Database:
   Chúng ta kết hợp cả 2 cơ chế của Redis trong file redis.conf:
   AOF (Append Only File) với appendfsync everysec: Ghi lại mọi thao tác ghi vào file log sau mỗi giây. Nếu crash, chúng ta chỉ mất tối đa 1 giây dữ liệu.
   RDB (Redis Database Snapshot): Chụp ảnh snapshot định kỳ (ví dụ: 15 phút một lần) giúp phục hồi hệ thống nhanh chóng khi khởi động lại.
2. Chiến lược Fallback tại tầng Ứng dụng (Java Spring Boot):
   Khi ứng dụng không thể kết nối tới Redis (ném ra ngoại lệ RedisConnectionFailureException), hệ thống sẽ kích hoạt luồng dự phòng:
   Luồng Đọc (Read Fallback): Nếu tìm trong Redis lỗi, hệ thống sẽ thực hiện truy vấn trực tiếp xuống SQL Database để lấy thông tin giỏ hàng cũ (được đồng bộ định kỳ trước đó) trả về cho cơ sỡ dữ liệu client.
   Luồng Ghi (Write Fallback): Khi người dùng thêm/sửa giỏ hàng mà Redis sập, ứng dụng sử dụng cơ chế Asynchronous Fallback Queue (hoặc ghi trực tiếp vào một bảng tạm cart_fallback trong SQL Database bằng một luồng xử lý riêng biệt) nhằm tránh gây nghẽn luồng chính của người dùng. Khi Redis hoạt động trở lại, một Background Worker sẽ đồng bộ ngược dữ liệu từ bảng tạm SQL này lên lại Redis.

Phần 4: Mã nguồn cấu hình Java Spring Boot (RedisTemplate)
Dưới đây là mã nguồn cấu hình lớp RedisConfig an toàn, tối ưu hiệu năng sử dụng Lettuce kết hợp Connection Pool (Commons-Pool2):
Java
package com.speedycart.config;

import org.apache.commons.pool2.impl.GenericObjectPoolConfig;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.data.redis.connection.RedisStandaloneConfiguration;
import org.springframework.data.redis.connection.lettuce.LettuceConnectionFactory;
import org.springframework.data.redis.connection.lettuce.LettucePoolingClientConfiguration;
import org.springframework.data.redis.core.RedisTemplate;
import org.springframework.data.redis.serializer.GenericJackson2JsonRedisSerializer;
import org.springframework.data.redis.serializer.StringRedisSerializer;

import java.time.Duration;

@Configuration
public class RedisConfig {

    @Value("${spring.redis.host:127.0.0.1}")
    private String redisHost;

    @Value("${spring.redis.port:6327}")
    private int redisPort;

    @Value("${spring.redis.password:}")
    private String redisPassword;

    @Bean
    public LettuceConnectionFactory redisConnectionFactory() {
        // 1. Cấu hình kết nối thông thường tới Redis
        RedisStandaloneConfiguration redisConfig = new RedisStandaloneConfiguration();
        redisConfig.setHostName(redisHost);
        redisConfig.setPort(redisPort);
        if (!redisPassword.isEmpty()) {
            redisConfig.setPassword(redisPassword);
        }

        // 2. Cấu hình Connection Pool (Tối ưu hóa tài nguyên kết nối)
        GenericObjectPoolConfig<?> poolConfig = new GenericObjectPoolConfig<>();
        poolConfig.setMaxTotal(20); // Số lượng kết nối tối đa
        poolConfig.setMaxIdle(10);  // Số lượng kết nối nhàn rỗi tối đa
        poolConfig.setMinIdle(2);   // Số lượng kết nối nhàn rỗi tối thiểu
        poolConfig.setMaxWait(Duration.ofMillis(2000)); // Thời gian chờ tối đa để lấy kết nối từ pool

        LettucePoolingClientConfiguration clientConfig = LettucePoolingClientConfiguration.builder()
                .commandTimeout(Duration.ofMillis(1000)) // Thời gian tối đa cho 1 command (Tránh treo luồng)
                .poolConfig(poolConfig)
                .build();

        return new LettuceConnectionFactory(redisConfig, clientConfig);
    }

    @Bean
    public RedisTemplate<String, Object> redisTemplate(LettuceConnectionFactory connectionFactory) {
        RedisTemplate<String, Object> template = new RedisTemplate<>();
        template.setConnectionFactory(connectionFactory);

        // 3. Cấu hình Serializer để dữ liệu lưu trữ dễ đọc và an toàn
        StringRedisSerializer stringSerializer = new StringRedisSerializer();
        GenericJackson2JsonRedisSerializer jsonSerializer = new GenericJackson2JsonRedisSerializer();

        // Sử dụng String cho Key và HashKey
        template.setKeySerializer(stringSerializer);
        template.setHashKeySerializer(stringSerializer);

        // Sử dụng Json cho Value và HashValue để lưu trữ Object phức tạp (thông tin sản phẩm, số lượng)
        template.setValueSerializer(jsonSerializer);
        template.setHashValueSerializer(jsonSerializer);

        template.afterPropertiesSet();
        return template;
    }

}
