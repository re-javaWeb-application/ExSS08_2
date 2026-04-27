# Phân tích lỗi lặp code trong DishController

## Nguyên tắc bị vi phạm

Việc lặp lại đoạn code `model.addAttribute("categories", ...)` trong cả 3 hàm `GET` đang vi phạm nguyên tắc **DRY - Don't Repeat Yourself**.

Theo nguyên tắc này, một logic nghiệp vụ chỉ nên được định nghĩa ở một nơi duy nhất. Danh sách "Nhóm món ăn" là dữ liệu dùng chung cho nhiều màn hình, nên nếu copy cùng một đoạn code vào từng action của Controller thì Controller sẽ bị phình to và khó bảo trì.

## Rủi ro khi mở rộng lên 20 trang

Nếu sau này có 20 trang đều cần dropdown "Nhóm món ăn", cách viết lặp code sẽ tạo ra các rủi ro:

- Khi cần thêm nhóm mới, ví dụ "Combo" hoặc "Món chay", lập trình viên phải sửa ở 20 nơi khác nhau.
- Nếu sửa thiếu một vài nơi, giao diện sẽ hiển thị dữ liệu không đồng nhất giữa các trang.
- Controller chứa nhiều code chuẩn bị dữ liệu lặp lại, làm lu mờ nhiệm vụ chính là điều hướng request và trả về view.
- Khả năng phát sinh lỗi tăng lên vì mỗi lần thay đổi nghiệp vụ đều phải kiểm tra nhiều method.
- Code review và testing mất thời gian hơn vì cùng một logic bị rải rác trong nhiều hàm.

## Hướng xử lý

Spring MVC hỗ trợ method-level `@ModelAttribute`. Khi đặt một method trong Controller và gắn `@ModelAttribute("categories")`, Spring sẽ tự gọi method đó trước các handler `@GetMapping` trong cùng Controller, sau đó đưa kết quả vào `Model`.

Nhờ vậy, danh sách `categories` chỉ cần viết một lần nhưng các view `dish-add`, `dish-edit`, và `dish-search` vẫn nhận được dữ liệu dropdown tự động.
"# ExSS08_2" 
