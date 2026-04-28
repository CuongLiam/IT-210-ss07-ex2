# 📝 BÀI 2 – TỐI ƯU HÓA FORM DROPDOWN VỚI @ModelAttribute

---

## I. Phân tích lỗi thiết kế

### 1. Đoạn code bị lặp

Trong `DishController`, cùng một logic được viết lại 3 lần:

```java id="p2d9l1"
List<String> categories = Arrays.asList(
    "Món chính", "Đồ uống", "Tráng miệng", "Topping"
);
model.addAttribute("categories", categories);
```

Xuất hiện trong:

* `showAddForm()`
* `showEditForm()`
* `showSearchPage()`

---

### 2. Vi phạm nguyên tắc gì?

👉 Vi phạm nguyên tắc **DRY (Don't Repeat Yourself)**

**Ý nghĩa:**

> Một logic chỉ nên tồn tại ở **duy nhất một nơi**

⛔ Code hiện tại:

* Lặp lại logic
* Khó bảo trì
* Dễ gây inconsistency

---

### 3. Rủi ro khi mở rộng hệ thống

Giả sử có **20 trang** đều cần `categories`:

❌ Nếu thay đổi dữ liệu:

```java id="x5n9t0"
"Món ăn chay"
```

👉 Bạn phải sửa ở 20 chỗ khác nhau

⛔ Rủi ro:

* Quên sửa → bug UI
* Sai lệch dữ liệu giữa các trang
* Tăng chi phí maintain
* Code ngày càng phình to

---

## II. Giải pháp – @ModelAttribute (Method-level)

Spring MVC cung cấp:

```java
@ModelAttribute("categories")
```

👉 Method này sẽ:

* Tự động chạy trước mọi handler (@GetMapping)
* Inject dữ liệu vào Model cho tất cả view

---

## III. Code DishController (Đã tối ưu)

```java id="c2r7kq"
package com.restaurant.controller;

import com.restaurant.model.Dish;
import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.ModelAttribute;

import java.util.Arrays;
import java.util.List;

@Controller
@RequestMapping("/merchant/dish")
public class DishController {

    // ✅ Chỉ viết 1 lần duy nhất
    @ModelAttribute("categories")
    public List<String> getCategories() {
        return Arrays.asList(
                "Món chính",
                "Đồ uống",
                "Tráng miệng",
                "Topping"
        );
    }

    // API 1: Form thêm mới
    @GetMapping("/add")
    public String showAddForm(@ModelAttribute("dish") Dish dish) {
        return "dish-add";
    }

    // API 2: Form chỉnh sửa
    @GetMapping("/edit")
    public String showEditForm(@ModelAttribute("dish") Dish dish) {
        dish.setName("Trà sữa");
        dish.setCategory("Đồ uống");
        return "dish-edit";
    }

    // API 3: Trang tìm kiếm
    @GetMapping("/search")
    public String showSearchPage() {
        return "dish-search";
    }
}
```

---

## IV. Ưu điểm sau khi refactor

| Trước               | Sau                |
| ------------------- | ------------------ |
| Lặp code 3 lần      | Chỉ 1 nơi duy nhất |
| Khó maintain        | Dễ bảo trì         |
| Dễ sai lệch dữ liệu | Đồng bộ tuyệt đối  |
| Controller phình to | Code gọn gàng      |

---

## V. Bài học rút ra

* Luôn áp dụng **DRY**
* Dữ liệu dùng chung → đưa về **@ModelAttribute**
* Giúp:

  * Code sạch hơn
  * Dễ mở rộng
  * Giảm bug

---

## VI. Kết luận

Sử dụng `@ModelAttribute` ở cấp method:

* Giúp inject dữ liệu dùng chung vào toàn bộ controller
* Là best practice trong Spring MVC cho form dropdown

---
