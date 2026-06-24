Prompt tối ưu:
Bạn là một Java Debugger chuyên nghiệp với kinh nghiệm thực tế về JDBC, RDBMS và xử lý ngoại lệ.

BỐI CẢNH:
Hệ thống SecureBank bị sập khi lưu giao dịch vào cơ sở dữ liệu quan hệ.
Ứng dụng Java ném ra DataIntegrityViolationException / JdbcSQLIntegrityConstraintViolationException.

MÃ NGUỒN GÂY LỖI (JAVA):

import java.sql.Connection;
import java.sql.PreparedStatement;

public class TransactionRepository {

    private Connection connection;

    public void saveTransaction(String transactionId, Long userId, double amount) throws Exception {
        // Lỗi logic: Không kiểm tra xem userId có tồn tại trong bảng Users hay không
        // Dẫn đến lỗi vi phạm khóa ngoại (Foreign Key Constraint Violation) dưới CSDL
        String sql = "INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?)";
        PreparedStatement ps = connection.prepareStatement(sql);
        ps.setString(1, transactionId);
        ps.setLong(2, userId);
        ps.setDouble(3, amount);
        ps.executeUpdate();
    }
}

STACK TRACE THỰC TẾ TỪ CONSOLE:

org.h2.jdbc.JdbcSQLIntegrityConstraintViolationException:
Referential integrity constraint violation:
"CONSTRAINT_FOREIGN_KEY_USER: PUBLIC.TRANSACTIONS FOREIGN KEY(USER_ID)
REFERENCES PUBLIC.USERS(ID) (99)";
SQL statement:
INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?)
[23506-214]

at org.h2.message.DbException.getJdbcSQLException(DbException.java:502)
at TransactionRepository.saveTransaction(TransactionRepository.java:13)
at Main.main(Main.java:10)

NHIỆM VỤ:
1. Giải nghĩa chi tiết thông báo lỗi từ Stack Trace.
2. Chỉ ra nguyên nhân gốc rễ (Root Cause) của sự cố.
3. Tối ưu lại phương thức saveTransaction theo yêu cầu:
    - Trước khi INSERT, phải kiểm tra userId có tồn tại trong bảng USERS hay không.
    - Nếu userId không tồn tại, ném ra ngoại lệ tùy chỉnh UserNotFoundException.
    - Không để lỗi Foreign Key do CSDL tự ném ra gây sập hệ thống.
4. Cung cấp mã nguồn TransactionRepository đã được sửa an toàn, rõ ràng, đúng chuẩn Java/JDBC.
5. Trình bày câu trả lời như một báo cáo gỡ lỗi chuyên nghiệp.

Phản hồi từ AI:
# BÁO CÁO GỠ LỖI HỆ THỐNG SECUREBANK
Chủ đề: JDBC – Foreign Key Constraint Violation

---

## 1. Phân tích chi tiết Stack Trace

### Ngoại lệ được ném ra

org.h2.jdbc.JdbcSQLIntegrityConstraintViolationException


Đây là ngoại lệ ở tầng **CSDL**, do H2 Database Engine ném ra khi dữ liệu vi phạm ràng buộc toàn vẹn.

---

### Thông báo lỗi chính

Referential integrity constraint violation:
"CONSTRAINT_FOREIGN_KEY_USER: PUBLIC.TRANSACTIONS FOREIGN KEY(USER_ID)
REFERENCES PUBLIC.USERS(ID) (99)"


Giải nghĩa:

- `TRANSACTIONS.USER_ID` là khóa ngoại
- Tham chiếu tới `USERS.ID`
- Giá trị `(99)` không tồn tại trong bảng `USERS`

Kết luận: hệ thống đang cố INSERT một transaction với `user_id = 99`
trong khi không có user tương ứng trong bảng USERS.

---

### Câu lệnh SQL gây lỗi

INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?)


SQL đúng cú pháp nhưng sai logic dữ liệu.

---

### Vị trí lỗi trong code

TransactionRepository.saveTransaction(TransactionRepository.java:13)


Lỗi xảy ra tại `ps.executeUpdate()`.

---

## 2. Nguyên nhân gốc rễ (Root Cause)

Nguyên nhân chính:

- Phương thức `saveTransaction` **không kiểm tra sự tồn tại của userId**
- Ứng dụng để CSDL tự phát hiện lỗi nghiệp vụ
- Dẫn đến ngoại lệ kỹ thuật làm sập hệ thống

Đây là lỗi thiết kế tầng persistence, không phải lỗi cú pháp SQL.

---

## 3. Chiến lược khắc phục

Mục tiêu:

- Kiểm tra dữ liệu ở tầng ứng dụng
- Không để CSDL tự ném lỗi Foreign Key
- Biến lỗi kỹ thuật thành lỗi nghiệp vụ có kiểm soát

Giải pháp:

1. Kiểm tra `userId` có tồn tại trong bảng USERS
2. Nếu không tồn tại, ném `UserNotFoundException`
3. Chỉ thực hiện INSERT khi dữ liệu hợp lệ

---

## 4. Mã nguồn đã sửa (Chuẩn JDBC, an toàn)

### Ngoại lệ tùy chỉnh

```java
public class UserNotFoundException extends Exception {
    public UserNotFoundException(Long userId) {
        super("User with ID " + userId + " does not exist.");
    }
}
TransactionRepository (đã sửa)
import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;

public class TransactionRepository {

    private final Connection connection;

    public TransactionRepository(Connection connection) {
        this.connection = connection;
    }

    public void saveTransaction(String transactionId, Long userId, double amount)
            throws SQLException, UserNotFoundException {

        if (!userExists(userId)) {
            throw new UserNotFoundException(userId);
        }

        String insertSql =
                "INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?)";

        try (PreparedStatement ps = connection.prepareStatement(insertSql)) {
            ps.setString(1, transactionId);
            ps.setLong(2, userId);
            ps.setDouble(3, amount);
            ps.executeUpdate();
        }
    }

    private boolean userExists(Long userId) throws SQLException {
        String checkSql = "SELECT 1 FROM users WHERE id = ?";

        try (PreparedStatement ps = connection.prepareStatement(checkSql)) {
            ps.setLong(1, userId);

            try (ResultSet rs = ps.executeQuery()) {
                return rs.next();
            }
        }
    }
}

5. Đánh giá trước và sau khi sửa
Trước khi sửa
Lỗi nghiệp vụ bị phát hiện bởi CSDL
Ngoại lệ kỹ thuật gây sập chương trình
Khó debug, khó kiểm soát luồng lỗi
Sau khi sửa
Kiểm tra dữ liệu chủ động ở tầng ứng dụng
Ngoại lệ nghiệp vụ rõ ràng (UserNotFoundException)
Không còn Foreign Key Exception từ CSDL
Code dễ đọc, dễ test, dễ mở rộng

6. Kết luận

Foreign Key Constraint không phải công cụ validate nghiệp vụ.
Nó chỉ là lớp phòng thủ cuối cùng của dữ liệu.

Ứng dụng phải chịu trách nhiệm kiểm tra logic trước khi ghi xuống CSDL
để đảm bảo tính ổn định và khả năng kiểm soát lỗi của hệ thống.