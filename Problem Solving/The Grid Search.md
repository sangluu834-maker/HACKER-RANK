# The Grid Search

Given an array of strings of digits, try to find the occurrence of a given pattern of digits. In the grid and pattern arrays, each string represents a row in the grid. For example, consider the following grid:

```text
1234567890  
0987654321  
1111111111  
1111111111  
2222222222  
```

The pattern array is:

```text
876543  
111111  
111111
```

The pattern begins at the second row and the third column of the grid and continues in the following two rows. The pattern is said to be present in the grid. The return value should be `YES` or `NO`, depending on whether the pattern is found. In this case, return `YES`.

---

### Function Description
Complete the `gridSearch` function in the editor below. It should return `YES` if the pattern exists in the grid, or `NO` otherwise.

`gridSearch` has the following parameter(s):
- `string G[R]`: the grid to search
- `string P[r]`: the pattern to search for

**Returns:**
- `string`: either `YES` or `NO`

---

### Input Format
The first line contains an integer $t$, the number of test cases.

Each of the $t$ test cases is represented as follows:
- The first line contains two space-separated integers $R$ and $C$, the number of rows in the search grid $G$ and the length of each row string.
- This is followed by $R$ lines, each with a string of $C$ digits that represent the grid $G$.
- The following line contains two space-separated integers, $r$ and $c$, the number of rows in the pattern grid $P$ and the length of each pattern row string.
- This is followed by $r$ lines, each with a string of $c$ digits that represent the pattern grid $P$.

### Constraints
- $1 \le t \le 5$
- $1 \le R, r, C, c \le 1000$
- $1 \le r \le R$
- $1 \le c \le C$

---

### Sample Test Cases

#### Sample Input
```text
2
10 10
7283455864
6731158619
8988242643
3830589324
2229505813
5633845374
6473530293
7053106601
0834282956
4607924137
3 4
9505
3845
3530
15 15
400453592126560
114213133098692
474386082879648
522356951189169
887109450487496
252802633388782
502771484966748
075975207693780
511799789562806
404007454272504
549043809916080
962410809534811
445893523733475
768705303214174
650629270887160
2 2
99
99
```

#### Sample Output
```text
YES
NO
```

**Explanation:**
- In the first test case, the pattern (`9505`, `3845`, `3530`) is present in the grid starting at row index $4$, column index $3$ (0-based).
- In the second test case, the pattern (`99`, `99`) is not found in the grid.

---

### Python 3 Solution

> **Ý tưởng giải thuật (Vét cạn kết hợp cắt nhánh sớm):**
> - Kích thước lưới lớn là $R \times C$, kích thước mẫu là $r \times c$.
> - Vị trí bắt đầu hợp lệ của góc trên-trái mẫu `P` trong lưới `G` là hàng `i` từ $0$ đến $R - r$ và cột `j` từ $0$ đến $C - c$.
> - Với mỗi hàng `i`:
>   - Duyệt cột `j` từ $0$ đến $C - c$.
>   - **Kiểm tra nhanh hàng đầu tiên:** Chỉ khi chuỗi con `G[i][j : j + c] == P[0]` thì mới tiếp tục kiểm tra các hàng còn lại `k` từ $1$ đến $r - 1$.
>   - Nếu có bất kỳ hàng `k` nào không khớp (`G[i + k][j : j + c] != P[k]`), dùng `break` để thoát vòng lặp trong ngay lập tức.
>   - Nếu khớp trọn vẹn cả `r` hàng, trả về `'YES'`.
> - **Độ phức tạp:** Trường hợp xấu nhất là $O((R - r + 1) \cdot (C - c + 1) \cdot r \cdot c)$, nhưng nhờ so sánh lát cắt chuỗi (`string slicing`) được tối ưu bằng C trong Python và dừng sớm khi không khớp hàng đầu, code chạy rất nhanh.

```python
import sys

def gridSearch(G, P):
    R = len(G)
    C = len(G[0])
    r = len(P)
    c = len(P[0])
    
    # Duyệt qua tất cả các vị trí (i, j) có thể là góc trên-trái của pattern P
    for i in range(R - r + 1):
        for j in range(C - c + 1):
            # Chỉ kiểm tra các hàng tiếp theo nếu hàng đầu tiên khớp
            if G[i][j : j + c] == P[0]:
                found = True
                for k in range(1, r):
                    if G[i + k][j : j + c] != P[k]:
                        found = False
                        break
                if found:
                    return "YES"
                    
    return "NO"

if __name__ == "__main__":
    t = int(input().strip())
    for _ in range(t):
        R, C = map(int, input().strip().split())
        G = [input().strip() for _ in range(R)]
        r, c = map(int, input().strip().split())
        P = [input().strip() for _ in range(r)]
        print(gridSearch(G, P))
```
