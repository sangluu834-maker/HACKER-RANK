# Halloween Sale

You wish to buy video games from the famous online video game store Mist.

Usually, all games are sold at the same price, $p$ dollars. However, they are planning to have the seasonal Halloween Sale next month in which you can buy games at a cheaper price. Specifically, the first game will cost $p$ dollars, and every subsequent game will cost $d$ dollars less than the previous one. This continues until the cost becomes less than or equal to $m$ dollars, after which every game will cost $m$ dollars. How many games can you buy during the Halloween Sale?

---

### Example
- $p = 20, d = 3, m = 6, s = 70$

The following are the costs of the first $11$ games, in order:
$$20, 17, 14, 11, 8, 6, 6, 6, 6, 6, 6$$

Start at $20$ units cost, reduce that by $3$ units each iteration until reaching a minimum possible price, $6$. Starting with $70$ units of currency in your Mist wallet, you can buy $5$ games: $20 + 17 + 14 + 11 + 8 = 70$.

---

### Function Description
Complete the `howManyGames` function below.

`howManyGames` has the following parameters:
- `int p`: the price of the first game
- `int d`: the discount from the previous game price
- `int m`: the minimum cost of a game
- `int s`: the starting budget

**Returns:**
- `int`: the number of games you can buy.

---

### Input Format
The first and only line of input contains four space-separated integers $p$, $d$, $m$, and $s$.

### Constraints
- $1 \le m \le p \le 100$
- $1 \le d \le 100$
- $1 \le s \le 10^4$

---

### Sample Test Cases

#### Sample Input 0
```text
20 3 6 80
```

#### Sample Output 0
```text
6
```

**Explanation 0:**
With a budget of $80$, you can buy $6$ games at a cost of $20 + 17 + 14 + 11 + 8 + 6 = 76$. A $7^{\text{th}}$ game for an additional $6$ units exceeds the budget.

#### Sample Input 1
```text
20 3 6 85
```

#### Sample Output 1
```text
7
```

**Explanation 1:**
With a starting budget of $85$, you can buy $7$ games since they cost $20 + 17 + 14 + 11 + 8 + 6 + 6 = 82$. An additional game at $6$ units exceeds the budget.

---

### Python 3 Solution

> **Ý tưởng mô phỏng trực tiếp:**
> - Khởi tạo biến đếm `games = 0` và giá game hiện tại `current_price = p`.
> - Lặp trong khi ngân sách còn lại `s >= current_price`:
>   1. Trừ tiền mua game: `s -= current_price`.
>   2. Tăng số lượng game đã mua: `games += 1`.
>   3. Cập nhật giá cho game tiếp theo nhưng không thấp hơn giá sàn $m$: `current_price = max(m, current_price - d)`.
> - Độ phức tạp thời gian: $O(s / m)$ (tối đa $10^4$ bước lặp, chạy cực nhanh).

```python
import os
import sys

def howManyGames(p, d, m, s):
    games = 0
    current_price = p
    
    while s >= current_price:
        s -= current_price
        games += 1
        # Giảm giá d đơn vị cho game tiếp theo, nhưng không thấp hơn giá sàn m
        current_price = max(m, current_price - d)
        
    return games

if __name__ == '__main__':
    fptr = open(os.environ['OUTPUT_PATH'], 'w')

    first_multiple_input = input().rstrip().split()

    p = int(first_multiple_input[0])
    d = int(first_multiple_input[1])
    m = int(first_multiple_input[2])
    s = int(first_multiple_input[3])

    answer = howManyGames(p, d, m, s)

    fptr.write(str(answer) + '\n')
    fptr.close()
```
