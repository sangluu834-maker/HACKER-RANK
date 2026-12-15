# Fair Rations

You are the benevolent ruler of Rankhacker Castle, and today you're distributing bread. Your subjects are in a line, and some of them already have some loaves. Times are hard and your castle's food stocks are dwindling, so you must distribute as few loaves as possible according to the following rules:

1. Every time you give a loaf of bread to some person $i$, you must also give a loaf of bread to the person immediately in front of or behind them in the line (i.e., persons $i + 1$ or $i - 1$).
2. After all the bread is distributed, each person must have an even number of loaves.

Given the number of loaves already held by each citizen, find and print the minimum number of loaves you must distribute to satisfy the two rules above. If this is not possible, print `NO`.

---

### Example
- $B = [4, 5, 6, 7]$

- We can first give a loaf to $i = 3$ and $i = 4$ so $B = [4, 5, 7, 8]$.
- Next we give a loaf to $i = 2$ and $i = 3$ and have $B = [4, 6, 8, 8]$ which satisfies our conditions.

All of the counts are now even numbers. We had to distribute $4$ loaves.

---

### Function Description
Complete the `fairRations` function in the editor below.

`fairRations` has the following parameter(s):
- `int B[N]`: the numbers of loaves each persons starts with

**Returns:**
- `string`: the minimum number of loaves required, cast as a string, or `'NO'`

---

### Input Format
The first line contains an integer $N$, the number of subjects in the bread line.
The second line contains $N$ space-separated integers $B[i]$.

### Constraints
- $2 \le N \le 1000$
- $1 \le B[i] \le 10$, where $0 \le i < N$

---

### Sample Test Cases

#### Sample Input 0
```text
5
2 3 4 5 6
```

#### Sample Output 0
```text
4
```

**Explanation 0:**
The initial distribution is $[2, 3, 4, 5, 6]$. The requirements can be met as follows:
1. Give $1$ loaf of bread each to the second and third people so that the distribution becomes $[2, 4, 5, 5, 6]$.
2. Give $1$ loaf of bread each to the third and fourth people so that the distribution becomes $[2, 4, 6, 6, 6]$.

Each of the $5$ subjects has an even number of loaves after $4$ loaves were distributed.

#### Sample Input 1
```text
2
1 2
```

#### Sample Output 1
```text
NO
```

**Explanation 1:**
The initial distribution is $[1, 2]$. As there are only $2$ people in the line, any time you give one person a loaf you must always give the other person a loaf. Because the first person has an odd number of loaves and the second person has an even number of loaves, no amount of distributed loaves will ever result in both subjects having an even number of loaves.

---

### Python 3 Solution

> **Ý tưởng giải thuật (Tham lam - Greedy):**
> - **Điều kiện bất biến:** Mỗi lần phát bánh luôn phát cho **2 người liền kề** (tổng số bánh của cả hàng tăng thêm $2$, là một số chẵn). Do đó, tính chẵn/lẻ của tổng số bánh ban đầu không bao giờ thay đổi. Nếu tổng ban đầu là số lẻ (`sum(B) % 2 != 0`), chắc chắn không thể làm cho tất cả mọi người có số bánh chẵn $\rightarrow$ trả về `'NO'`.
> - **Chiến lược tối ưu:** Duyệt từ trái sang phải ($i$ từ $0$ đến $N - 2$). Bất cứ khi nào gặp người thứ $i$ đang có số bánh lẻ (`B[i] % 2 != 0`), ta bắt buộc phải phát $1$ ổ cho người $i$ và $1$ ổ cho người kế tiếp $i + 1$ (tăng tổng bánh đã phát thêm `2`).
> - Vì tổng ban đầu là chẵn nên sau khi xử lý xong từ $0$ đến $N - 2$, người cuối cùng $N - 1$ tự động có số bánh chẵn.
> - **Độ phức tạp:** Thời gian $O(N)$, không gian $O(1)$.

```python
import os
import sys

def fairRations(B):
    # Nếu tổng số bánh ban đầu là lẻ thì không thể chia chẵn cho tất cả
    if sum(B) % 2 != 0:
        return 'NO'
    
    loaves_given = 0
    for i in range(len(B) - 1):
        if B[i] % 2 != 0:
            B[i] += 1
            B[i + 1] += 1
            loaves_given += 2
            
    return str(loaves_given)

if __name__ == '__main__':
    fptr = open(os.environ['OUTPUT_PATH'], 'w')

    N = int(input().strip())

    B = list(map(int, input().rstrip().split()))

    result = fairRations(B)

    fptr.write(result + '\n')

    fptr.close()
```
