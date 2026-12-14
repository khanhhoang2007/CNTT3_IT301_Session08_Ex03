# Phân tích lỗi: bỏ bài hát khỏi danh sách phát

## 1. Sau remove("ZM003"), tail trỏ tới node nào? Node đó còn trong danh sách không?

`tail` vẫn trỏ tới `ZM003`. Node này không còn trong danh sách vì `ZM002.next` đã là `None`.

## 2. add_last("ZM004") nối vào node nào? Vì sao duyệt từ head không thấy ZM004?

Nối vào `ZM003` (vì `tail` đang ở đó). Từ `head` không đi tới được `ZM003`, nên cũng không thấy `ZM004`.

## 3. Lệnh cần thêm trong remove để tail đúng khi xóa node cuối

Thêm trong khối `if` tìm thấy bài, trước dòng `prev.next = prev.next.next`:

```python
if prev.next is self.tail:
    self.tail = prev
```

## 4. Vì sao remove("ZM001") trả về False?

Vòng lặp so sánh `prev.next.value`, tức là bắt đầu từ node thứ hai. Node `head` không bao giờ được so sánh.

## 5. Đoạn mã xử lý trường hợp bài cần xóa nằm ở head

```python
if self.head.value == code:
    self.remove_first()    # đã lo head, tail, size
    return True
```

## 6. remove_first còn thiếu gì khi xóa node duy nhất và khi cập nhật size?

- (a) Xóa node duy nhất: thiếu gán `self.tail = None`.
- (b) Thiếu `self.size -= 1`.

## 7. Vì sao remove_first() cuối cùng báo AttributeError? Cần kiểm tra gì, báo lỗi nào?

Danh sách đã rỗng, `head` là `None`, mà `None` không có `.value`. Đầu phương thức cần kiểm tra `self.head is None`, rồi `raise IndexError("danh sách phát đang trống")`.

## 8. Gọi remove("ZM001") trên danh sách rỗng với mã hiện tại thì sao?

`prev` là `None`, nên `prev.next` báo `AttributeError: 'NoneType' object has no attribute 'next'`.

## Hình vẽ: danh sách trước và sau khi xóa

Trước khi xóa:

```
head                         tail
 |                            |
ZM001  ->  ZM002  ->  ZM003  ->  None        size = 3
```

Xóa node đầu (`ZM001`): dời `head`.

```
head             tail
 |                |
ZM002  ->  ZM003  ->  None                   size = 2
```

Xóa node giữa (`ZM002`): nối `ZM001` thẳng tới `ZM003`.

```
head             tail
 |                |
ZM001  ->  ZM003  ->  None                   size = 2
```

Xóa node cuối (`ZM003`): `tail` lùi về `ZM002`.

```
head             tail
 |                |
ZM001  ->  ZM002  ->  None                   size = 2
```
