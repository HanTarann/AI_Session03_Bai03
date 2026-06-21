# BÀI TẬP VỀ NHÀ: SESSION 3 - BÀI 3
**Họ và tên:** Trần Khánh An  
**Mã sinh viên:** PTIT118  
**Tên file:** SS03_HW03_TranKhanhAn_PTIT118.md

---

## 1. PHÂN TÍCH LÝ DO THẤT BẠI CỦA PROMPT THÔ

Prompt ban đầu: *"Code này có chạy được không?"* thất bại trong việc bắt lỗi logic và trường hợp biên (edge cases) vì các lý do sau:

* **Quá chung chung (Thiếu Goal & Context):** Câu hỏi "chạy được không" thường dẫn hướng AI đi kiểm tra lỗi cú pháp (Syntax Error) cơ bản. Vì đoạn code trên hoàn toàn hợp lệ về mặt cú pháp Java (viết đúng quy tắc, kiểu dữ liệu), AI sẽ đánh giá là "có thể chạy biên dịch được" mà bỏ qua bước kiểm thử dữ liệu đầu vào.
* **Không có góc nhìn đa chiều (Thiếu Role):** Không đóng vai người kiểm thử (Tester/QA), AI sẽ tự mặc định một kịch bản lý tưởng (Happy Path) – tức là người dùng sẽ luôn truyền vào một List có phần tử bình thường. Nó không được kích hoạt "tư duy phá hoại" để tìm cách làm sập hệ thống bằng dữ liệu bất thường.
* **Không nhắc nhở về trường hợp biên (Thiếu Constraint):** Nếu không yêu cầu rà soát các trường hợp ngoại lệ (Exceptions), AI sẽ không đánh giá hành vi của code khi List bị `null` (gây ra `NullPointerException` ở vòng lặp for) hoặc rỗng (chia cho 0).

---

## 2. NỘI DUNG PROMPT TỐI ƯU (Áp dụng 5 thành phần cốt lõi)

```text
Hãy đóng vai trò là một Chuyên gia Kiểm thử (Senior QA/Tester) kết hợp Kỹ sư Java dày dặn kinh nghiệm. (Role)

Nhiệm vụ của bạn là kiểm tra, phát hiện các lỗi logic tiềm ẩn và các trường hợp biên (edge cases) có thể làm sập chương trình đối với hàm tính giá trị trung bình dưới đây. Sau đó, hãy sửa lại mã nguồn cho an toàn và viết test case kiểm thử. (Goal)

Đoạn code hiện tại (ngôn ngữ Java): (Context)
public class AverageCalculator {
    public static double calculateAverage(List<Integer> numbers) {
        int sum = 0;
        for (int num : numbers) {
            sum += num;
        }
        return (double) sum / numbers.size();
    }
}

Ràng buộc (Constraint):
1. Phân tích chi tiết những gì sẽ xảy ra nếu đầu vào là `null` hoặc một List rỗng.
2. Mã nguồn sửa đổi phải xử lý triệt để các ngoại lệ trên (ví dụ: ném ra IllegalArgumentException kèm thông báo rõ ràng).
3. Sử dụng thư viện JUnit 5 để viết các Test Case bao phủ cả "Happy Path" (đường đi chuẩn) và "Edge Cases" (trường hợp biên).

Định dạng đầu ra (Format):
Trình bày dưới dạng các khối mã (markdown code blocks) riêng biệt cho đoạn phân tích lỗi, mã nguồn Java đã sửa, và mã nguồn JUnit test case.
```

---

## 3. PHẢN HỒI TỪ AI DỰA TRÊN PROMPT TỐI ƯU

```markdown
Chào bạn, dưới góc độ của một Senior QA/Tester, tôi đã review đoạn code Java của bạn. Mặc dù code có thể biên dịch thành công, nhưng nó chứa những rủi ro chết người khi chạy thực tế (Runtime) nếu không kiểm soát tốt dữ liệu đầu vào. 

### 1. Phân tích các lỗi tiềm ẩn (Trường hợp biên)
Đoạn code ban đầu sẽ gặp lỗi ở 2 trường hợp biên cực kỳ phổ biến sau:
- **Trường hợp 1: `numbers == null`**
  Khi gọi vòng lặp `for (int num : numbers)`, Java ngầm định gọi `numbers.iterator()`. Nếu `numbers` là null, chương trình sẽ lập tức ném ra lỗi `NullPointerException` (NPE) và crash.
- **Trường hợp 2: `numbers.isEmpty()` (List rỗng, size = 0)**
  Nếu list rỗng, vòng lặp for không chạy, `sum` giữ giá trị 0. Phép toán trả về là `(double) 0 / 0`. Trong Java, số thực chia cho 0 không ném ra `ArithmeticException` như số nguyên, mà nó trả về giá trị **`NaN` (Not a Number)**. Trả về `NaN` sẽ làm hỏng toàn bộ các logic tính toán tài chính hoặc thống kê ở các module phía sau mà không hề báo lỗi ngay, cực kỳ nguy hiểm.

### 2. Mã nguồn Java đã sửa lỗi
Để khắc phục, chúng ta áp dụng tư duy "Fail-fast" (Lỗi sớm) - kiểm tra dữ liệu và chặn ngay từ đầu hàm.

```java
import java.util.List;

public class AverageCalculator {
    public static double calculateAverage(List<Integer> numbers) {
        // Kiểm tra trường hợp biên (Guard clauses)
        if (numbers == null || numbers.isEmpty()) {
            throw new IllegalArgumentException("Danh sách đầu vào không được phép null hoặc rỗng.");
        }
        
        int sum = 0;
        for (Integer num : numbers) {
            // Đề phòng trường hợp phần tử bên trong list bị null
            if (num != null) {
                sum += num;
            }
        }
        
        return (double) sum / numbers.size();
    }
}
```

### 3. JUnit 5 Test Case bao phủ các trường hợp
Đây là bộ Test Case chuẩn sử dụng JUnit 5 để đảm bảo hàm hoạt động chính xác trong mọi tình huống.

```java
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

import java.util.Arrays;
import java.util.Collections;
import java.util.List;

class AverageCalculatorTest {

    // 1. Kiểm thử Happy Path (Đường đi chuẩn)
    @Test
    void testCalculateAverage_ValidList() {
        List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5);
        double result = AverageCalculator.calculateAverage(numbers);
        assertEquals(3.0, result, "Giá trị trung bình của (1,2,3,4,5) phải là 3.0");
    }

    // 2. Kiểm thử Edge Case: List bị Null
    @Test
    void testCalculateAverage_NullListThrowsException() {
        Exception exception = assertThrows(IllegalArgumentException.class, () -> {
            AverageCalculator.calculateAverage(null);
        });
        assertEquals("Danh sách đầu vào không được phép null hoặc rỗng.", exception.getMessage());
    }

    // 3. Kiểm thử Edge Case: List rỗng (Empty List)
    @Test
    void testCalculateAverage_EmptyListThrowsException() {
        Exception exception = assertThrows(IllegalArgumentException.class, () -> {
            AverageCalculator.calculateAverage(Collections.emptyList());
        });
        assertEquals("Danh sách đầu vào không được phép null hoặc rỗng.", exception.getMessage());
    }
    
    // 4. Kiểm thử Edge Case: List có chứa phần tử null
    @Test
    void testCalculateAverage_ListContainsNullElements() {
        List<Integer> numbers = Arrays.asList(4, null, 6);
        // Do phần tử null bị bỏ qua, tổng là 10, size list là 3. Trung bình: 10 / 3
        double result = AverageCalculator.calculateAverage(numbers);
        assertEquals(3.3333, result, 0.0001); 
    }
}
```
```
