# C1 - Việc đến hạn hôm nay

## Phân tích lỗi trong diff của agent

**Dòng 2:**
```javascript
const today = now.toISOString().slice(0, 10);
```
Sai vì `toISOString()` chuyển thời gian sang UTC trước khi lấy ngày. Điều này có thể khiến ngày hôm nay bị lệch so với giờ máy, đặc biệt vào sáng sớm hoặc tối muộn.

**Dòng 3:**
```javascript
return tasks.filter(t => t.due === today);
```
Sai vì chỉ kiểm tra ngày đến hạn mà không kiểm tra trạng thái hoàn thành. Do đó, những việc đã hoàn thành nhưng có hạn hôm nay vẫn xuất hiện.

## Cách khắc phục

Sử dụng `todayLocal(now)` để lấy ngày theo giờ máy và bổ sung điều kiện `!t.done` để loại bỏ các việc đã hoàn thành.

```javascript
function dueToday(tasks, now) {
  const today = todayLocal(now);
  return tasks.filter(t => !t.done && t.due === today);
}
```

## Kết quả mong đợi

| Thời điểm | Kết quả |
|---|---|
| 09:00 ngày 07/12/2026 | T2 |
| 06:30 ngày 08/12/2026 | T4, T6 |
| 23:30 ngày 06/12/2026 | T1 |
| 00:00 ngày 01/01/2027 | T7 |

