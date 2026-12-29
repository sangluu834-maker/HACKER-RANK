# Strange Counter

There is a strange counter. At the first second, it displays the number $3$. Each second, the number displayed by decrements by $1$ until it reaches $1$. In the next second, the timer resets to $2 \times \text{the initial number for the prior cycle}$ and continues counting down.

The first three cycles are:
- **Cycle 1:** starts at $t = 1$ with value $3$, counts down: $3, 2, 1$ (length $3$, ends at $t = 3$).
- **Cycle 2:** starts at $t = 4$ with value $6$, counts down: $6, 5, 4, 3, 2, 1$ (length $6$, ends at $t = 9$).
- **Cycle 3:** starts at $t = 10$ with value $12$, counts down: $12, 11, \dots, 1$ (length $12$, ends at $t = 21$).

Find and print the value displayed by the counter at time $t$.

---

### Function Description
Complete the `strangeCounter` function in the editor below.

`strangeCounter` has the following parameter(s):
- `int t`: an integer

**Returns:**
- `int`: the value displayed at time $t$

---

### Input Format
A single integer, the value of $t$.

### Constraints
- $1 \le t \le 10^{12}$

### Subtask
- $1 \le t \le 10^5$ for $60\%$ of the maximum score.

---

### Sample Test Cases

#### Sample Input
```text
4
```

#### Sample Output
```text
6
```

**Explanation:**
Time $t = 4$ marks the beginning of the second cycle. It is double the number displayed at the beginning of the first cycle: $2 \times 3 = 6$.

---

### Python 3 Solution

> **Ý tưởng giải thuật (Nhảy theo từng chu kỳ):**
> - Vì $t$ có thể lên đến $10^{12}$, ta không thể mô phỏng từng giây một (sẽ bị quá thời gian - TLE).
> - Thay vào đó, ta nhảy thẳng qua từng chu kỳ:
>   - Khởi tạo `rem = 3` (độ dài / giá trị khởi đầu của chu kỳ hiện tại).
>   - Trong khi `t > rem`, nghĩa là thời điểm `t` nằm ở các chu kỳ sau:
>     - Trừ đi độ dài chu kỳ hiện tại: `t -= rem`.
>     - Nhân đôi độ dài cho chu kỳ kế tiếp: `rem *= 2`.
> - Khi vòng lặp kết thúc, `t` nằm gọn trong chu kỳ hiện tại (với $1 \le t \le \text{rem}$).
> - Vì bộ đếm đếm ngược từ `rem` về `1`, giá trị hiển thị tại giây thứ `t` trong chu kỳ đó là:
>   $$\text{result} = \text{rem} - t + 1$$
> - **Độ phức tạp:** Thời gian $O(\log t)$ (với $t = 10^{12}$ chỉ lặp khoảng $39$ lần), không gian $O(1)$.

```python
import sys

def strangeCounter(t):
    rem = 3
    while t > rem:
        t = t - rem
        rem *= 2
    return rem - t + 1

if __name__ == '__main__':
    t = int(input().strip())
    print(strangeCounter(t))
```
