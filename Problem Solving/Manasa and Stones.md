# Manasa and Stones

Manasa is out on a hike with friends. She finds a trail of stones with numbers on them. She starts following the trail and notices that any two consecutive stones' numbers differ by one of two values. Legend has it that there is a treasure trove at the end of the trail. If Manasa can guess the value of the last stone, the treasure will be hers.

---

### Example
- $n = 2$
- $a = 2$
- $b = 3$

She finds $2$ stones and their differences are $a = 2$ or $b = 3$. We know she starts with a $0$ stone not included in her count. The permutations of differences for the two stones are $2\text{ or }3$. Looking at each scenario, stones might have $[2, 4], [2, 5], [3, 5]$ or $[3, 6]$ on them. The last stone might have any of $4, 5$, or $6$ on its face.

Compute all possible numbers that might occur on the last stone given a starting stone with a $0$ on it, a number of additional stones found, and the possible differences between consecutive stones. Order the list ascending.

---

### Function Description
Complete the `stones` function in the editor below.

`stones` has the following parameter(s):
- `int n`: the number of non-zero stones
- `int a`: one possible integer difference
- `int b`: another possible integer difference

**Returns:**
- `int[]`: all possible values of the last stone, sorted ascending

---

### Input Format
The first line contains an integer $T$, the number of test cases.

Each test case contains $3$ lines:
- The first line contains $n$, the number of non-zero stones found.
- The second line contains $a$, one possible difference.
- The third line contains $b$, the other possible difference.

### Constraints
- $1 \le T \le 10$
- $1 \le n, a, b \le 10^3$

---

### Sample Test Cases

#### Sample Input
```text
2
3
1
2
4
10
100
```

#### Sample Output
```text
2 3 4
30 120 210 300
```

**Explanation:**
With differences $1$ and $2$, all possible series for the first test case are given below:
- $0, 1, 2$
- $0, 1, 3$
- $0, 2, 3$
- $0, 2, 4$

Hence the answer `2 3 4`.

With differences $10$ and $100$, all possible series for the second test case are the following:
- $0, 10, 20, 30$
- $0, 10, 20, 120$
- $0, 10, 110, 120$
- $0, 10, 110, 210$
- $0, 100, 110, 120$
- $0, 100, 110, 210$
- $0, 100, 200, 210$
- $0, 100, 200, 300$

Hence the answer `30 120 210 300`.

---

### Python 3 Solution

> **Ý tưởng giải thuật:**
> - Giữa viên đá đầu tiên (giá trị `0`) và viên đá thứ `n` có tất cả `n - 1` bước nhảy (tức là `n - 1` lần cộng thêm `a` hoặc `b`).
> - Do phép cộng có tính giao hoán, giá trị của viên đá cuối cùng chỉ phụ thuộc vào **số lần chọn `a`** và **số lần chọn `b`**, không phụ thuộc vào thứ tự.
> - Nếu ta chọn `b` đúng `i` lần (với $i$ chạy từ $0$ đến $n - 1$), thì số lần chọn `a` sẽ là $(n - 1 - i)$. Giá trị viên đá cuối cùng là:
>   $$\text{val} = (n - 1 - i) \times a + i \times b$$
> - **Tránh trùng lặp & tối ưu:** Nếu `a == b`, tất cả các cách chọn đều cho ra cùng một giá trị duy nhất là `[(n - 1) * a]`. Dùng `set` để loại bỏ giá trị trùng lặp rồi sắp xếp tăng dần bằng `sorted()`.
> - **Độ phức tạp:** Thời gian $O(n)$, không gian $O(n)$.

```python
import os
import sys

def stones(n, a, b):
    # Trường hợp đặc biệt khi hai hiệu số bằng nhau
    if a == b:
        return [(n - 1) * a]
    
    # Đảm bảo a nhỏ hơn b để kết quả tự động tăng dần, không cần sort
    if a > b:
        a, b = b, a
        
    result = []
    for i in range(n):
        val = (n - 1 - i) * a + i * b
        result.append(val)
        
    return result

if __name__ == '__main__':
    T = int(input().strip())

    for _ in range(T):
        n = int(input().strip())
        
