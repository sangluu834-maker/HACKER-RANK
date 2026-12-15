# Cavity Map

You are given a square map as a matrix of integer strings. Each cell of the map has a value denoting its depth. We will call a cell of the map a **cavity** if and only if this cell is not on the border of the map and each cell adjacent to it has strictly smaller depth. Two cells are adjacent if they have a common side, or edge.

Find all the cavities on the map and replace their depths with the uppercase character `X`.

---

### Example
The grid is rearranged for clarity:
```text
989
191
111
```

Return:
```text
989
1X1
111
```

The center cell was deeper than those on its edges: $[8, 1, 1, 1]$. The deep cells in the top two corners do not share an edge with the center cell, and none of the border cells is eligible.

---

### Function Description
Complete the `cavityMap` function in the editor below.

`cavityMap` has the following parameter(s):
- `string grid[n]`: each string represents a row of the grid

**Returns:**
- `string[n]`: the modified grid

---

### Input Format
The first line contains an integer $n$, the number of rows and columns in the grid.
Each of the following $n$ lines (rows) contains $n$ positive digits without spaces (columns) that represent the depth at $\text{grid}[r][c]$.

### Constraints
- $1 \le n \le 100$

---

### Sample Test Cases

#### Sample Input
```text
4
1112
1912
1892
1234
```

#### Sample Output
```text
1112
1X12
18X2
1234
```

**Explanation:**
The two cells with the depth of $9$ are not on the border and are surrounded on all sides by shallower cells. Their values are replaced by `X`.

---

### Python 3 Solution

> **Ý tưởng giải thuật:**
> - **Phạm vi duyệt:** Các ô nằm ở đường biên (hàng $0$, hàng $n-1$, cột $0$, cột $n-1$) không bao giờ là hố sâu (`cavity`), nên ta chỉ duyệt các ô bên trong với $1 \le r \le n - 2$ và $1 \le c \le n - 2$.
> - **Tránh ghi đè dữ liệu đang đọc:** Tạo một bản sao ma trận dạng danh sách các ký tự (`res = [list(row) for row in grid]`), nhưng **luôn so sánh trên mảng gốc `grid`**. Nếu sửa trực tiếp trên `grid`, ký tự `'X'` vừa gán sẽ làm sai lệch phép so sánh của các ô kế bên (vì trong bảng mã ASCII, `'X'` lớn hơn các chữ số `'0'`–`'9'`).
> - **So sánh 4 hướng:** Kiểm tra `grid[r][c]` có lớn hơn hẳn cả 4 ô kề cạnh: trên `(r - 1, c)`, dưới `(r + 1, c)`, trái `(r, c - 1)`, phải `(r, c + 1)`.
> - **Độ phức tạp:** Thời gian $O(n^2)$, không gian $O(n^2)$.

```python
import os
import sys

def cavityMap(grid):
    n = len(grid)
    res = [list(row) for row in grid]
    
    for r in range(1, n - 1):
        for c in range(1, n - 1):
            curr = grid[r][c]
            if (curr > grid[r - 1][c] and
                curr > grid[r + 1][c] and
                curr > grid[r][c - 1] and
                curr > grid[r][c + 1]):
                res[r][c] = 'X'
                
    return [''.join(row) for row in res]

if __name__ == '__main__':
    fptr = open(os.environ['OUTPUT_PATH'], 'w')

    n = int(input().strip())

    grid = []

    for _ in range(n):
        grid_item = input()
        grid.append(grid_item)

    result = cavityMap(grid)

    fptr.write('\n'.join(result))
    fptr.write('\n')

    fptr.close()
```
