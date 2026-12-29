# Happy Ladybugs

Happy Ladybugs is a board game having the following properties:

- The board is represented by a string, $b$, of length $n$. The $i^{\text{th}}$ character of the string, $b[i]$, denotes the $i^{\text{th}}$ cell of the board.
- If $b[i]$ is an underscore (i.e., `_`), it means the $i^{\text{th}}$ cell of the board is empty.
- If $b[i]$ is an uppercase English alphabetic letter (`ascii[A-Z]`), it means the $i^{\text{th}}$ cell contains a ladybug of color $b[i]$.
- String $b$ will not contain any other characters.
- A ladybug is happy only when its left or right adjacent cell (i.e., $b[i \pm 1]$) is occupied by another ladybug having the same color.
- In a single move, you can move a ladybug from its current position to any empty cell.

Given the values of $n$ and $b$ for $g$ games of Happy Ladybugs, determine if it's possible to make all the ladybugs happy. For each game, return `YES` if all the ladybugs can be made happy through some number of moves. Otherwise, return `NO`.

---

### Example
- $b = \text{"YYR\_B\_BR"}$

You can move the rightmost `B` and `R` to make `YYRRBB__` and all the ladybugs are happy. Return `YES`.

---

### Function Description
Complete the `happyLadybugs` function in the editor below.

`happyLadybugs` has the following parameters:
- `string b`: the initial positions and colors of the ladybugs

**Returns:**
- `string`: either `YES` or `NO`

---

### Input Format
The first line contains an integer $g$, the number of games.

The next $g$ pairs of lines are in the following format:
- The first line contains an integer $n$, the number of cells on the board.
- The second line contains a string $b$ that describes the $n$ cells of the board.

### Constraints
- $1 \le g, n \le 100$
- $b[i] \in \{\text{'\_'}, \text{'A'-'Z'}\}$

---

### Sample Test Cases

#### Sample Input 0
```text
4
7
RBY_YBR
6
X_Y__X
2
__
6
B_RRBR
```

#### Sample Output 0
```text
YES
NO
YES
YES
```

**Explanation 0:**
1. Move the ladybugs to group matching colors together (`RRBBYY_`). All ladybugs are happy $\rightarrow$ `YES`.
2. There is only one `Y`, so it can never be happy $\rightarrow$ `NO`.
3. There are no unhappy ladybugs (all cells are empty) $\rightarrow$ `YES`.
4. Move the rightmost `B` and `R` to form `BBRRR_` $\rightarrow$ `YES`.

#### Sample Input 1
```text
5
5
AABBC
7
AABBC_C
1
_
10
DD__FQ_QQF
6
AABCBC
```

#### Sample Output 1
```text
NO
YES
YES
YES
NO
```

---

### Python 3 Solution

> **Ý tưởng giải thuật (Đếm tần suất & xét 2 trường hợp):**
> - **Điều kiện 1 (Không có con bọ nào đơn độc):** Đếm số lần xuất hiện của từng màu bọ (trừ dấu `_`). Nếu có bất kỳ màu nào chỉ xuất hiện đúng **1 lần**, chắc chắn con bọ đó không bao giờ có bạn cùng màu bên cạnh $\rightarrow$ trả về `"NO"`.
> - **Điều kiện 2 (Kiểm tra ô trống `_`):**
>   - Nếu có ít nhất **1 ô trống (`_`)** trên bàn cờ: Ta luôn có thể dùng ô trống đó làm chỗ trung chuyển để sắp xếp lại toàn bộ các con bọ cùng màu đứng cạnh nhau. Vì Điều kiện 1 đã đảm bảo mỗi màu có từ 2 con trở lên $\rightarrow$ chắc chắn trả về `"YES"`.
>   - Nếu **không có ô trống nào (`'_' not in b`)**: Không thể di chuyển bất kỳ con bọ nào. Do đó, mọi con bọ bắt buộc phải **đã hạnh phúc sẵn** ngay từ đầu (mỗi vị trí `i` phải giống với `b[i - 1]` hoặc `b[i + 1]`).
> - **Độ phức tạp:** Thời gian $O(n)$, không gian $O(1)$ (vì chỉ có tối đa 26 chữ cái tiếng Anh in hoa).

```python
import sys

def happyLadybugs(b):
    # Đếm số lần xuất hiện của từng màu (bỏ qua dấu '_')
    counts = {}
    for ch in b:
        if ch != '_':
            counts[ch] = counts.get(ch, 0) + 1
            
    # 1. Nếu có bất kỳ màu nào chỉ xuất hiện đúng 1 lần -> không thể hạnh phúc
    for color, count in counts.items():
        if count == 1:
            return "NO"
            
    # 2. Nếu có ít nhất 1 ô trống '_' -> luôn có thể hoán đổi để gom nhóm cùng màu
    if '_' in b:
        return "YES"
        
    # 3. Nếu không có ô trống -> kiểm tra xem mọi con bọ đã hạnh phúc sẵn chưa
    n = len(b)
    for i in range(n):
        left_same = (i > 0 and b[i] == b[i - 1])
        right_same = (i < n - 1 and b[i] == b[i + 1])
        if not (left_same or right_same):
            return "NO"
            
    return "YES"

if __name__ == "__main__":
    g = int(input().strip())
    for _ in range(g):
        n = int(input().strip())
        b = input().strip()
        print(happyLadybugs(b))
```
