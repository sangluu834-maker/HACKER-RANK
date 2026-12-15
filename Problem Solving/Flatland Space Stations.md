# Flatland Space Stations

Flatland is a country with a number of cities, some of which have space stations. Cities are numbered consecutively and each has a road of $1\text{ km}$ length connecting it to the next city. It is not a circular route, so the first city doesn't connect with the last city. Determine the maximum distance from any city to its nearest space station.

---

### Example
- $n = 3$
- $c = [1]$

There are $n = 3$ cities and city $1$ has a space station. They occur consecutively along a route. City $0$ is $1$ unit away and city $2$ is $1$ unit away. City $1$ is $0$ units from its nearest space station as one is located there. The maximum distance is $1$.

---

### Function Description
Complete the `flatlandSpaceStations` function in the editor below.

`flatlandSpaceStations` has the following parameter(s):
- `int n`: the number of cities
- `int c[m]`: the indices of cities with a space station

**Returns:**
- `int`: the maximum distance any city is from a space station

---

### Input Format
The first line consists of two space-separated integers, $n$ and $m$.
The second line contains $m$ space-separated integers, the indices of each city that has a space-station. These values are unordered and distinct.

### Constraints
- $1 \le n \le 10^5$
- $1 \le m \le n$
- There will be at least $1$ city with a space station.
- No city has more than one space station.

---

### Sample Test Cases

#### Sample Input 0
```text
5 2
0 4
```

#### Sample Output 0
```text
2
```

**Explanation 0:**
The distance to the nearest space station for each city is listed below:
- $\text{city } 0$ has distance $0$, as it contains a space station.
- $\text{city } 1$ has distance $1$ to the space station in $0$.
- $\text{city } 2$ has distance $2$ to the space stations in $0$ and $4$.
- $\text{city } 3$ has distance $1$ to the space station in $4$.
- $\text{city } 4$ has distance $0$, as it contains a space station.

We then take $\max(0, 1, 2, 1, 0) = 2$.

#### Sample Input 1
```text
6 6
0 1 2 4 3 5
```

#### Sample Output 1
```text
0
```

**Explanation 1:**
In this sample, $n = m$ so every city has a space station and we print $0$ as our answer.

---

### Python 3 Solution

> **Ý tưởng giải thuật:**
> - Thay vì duyệt qua từng thành phố $0 \dots n-1$ (dễ tốn $O(n \times m)$), ta chỉ cần sắp xếp mảng các trạm vũ trụ `c` theo thứ tự tăng dần.
> - Khoảng cách xa nhất chỉ có thể rơi vào 1 trong 3 trường hợp:
>   1. **Đầu trái tuyến đường:** Khoảng cách từ thành phố đầu tiên (`0`) đến trạm vũ trụ đầu tiên (`c[0]`), bằng `c[0] - 0 = c[0]`.
>   2. **Đầu phải tuyến đường:** Khoảng cách từ trạm vũ trụ cuối cùng (`c[-1]`) đến thành phố cuối cùng (`n - 1`), bằng `(n - 1) - c[-1]`.
>   3. **Khoảng giữa 2 trạm liên tiếp `c[i]` và `c[i+1]`:** Thành phố nằm chính giữa đoạn này sẽ xa cả hai trạm nhất, với khoảng cách là `(c[i+1] - c[i]) // 2`.
> - **Độ phức tạp:** Thời gian $O(m \log m)$ do bước sắp xếp (nhanh hơn nhiều so với $O(n \cdot m)$ khi $n = 10^5$), không gian $O(1)$.

```python
import os
import sys

def flatlandSpaceStations(n, c):
    c.sort()
    
    # Khoảng cách từ thành phố đầu (0) đến trạm đầu tiên
    # và từ trạm cuối cùng đến thành phố cuối (n - 1)
    max_dist = max(c[0], (n - 1) - c[-1])
    
    # Khoảng cách lớn nhất nằm giữa hai trạm vũ trụ liên tiếp
    for i in range(len(c) - 1):
        dist = (c[i + 1] - c[i]) // 2
        if dist > max_dist:
            max_dist = dist
            
    return max_dist

if __name__ == '__main__':
    fptr = open(os.environ['OUTPUT_PATH'], 'w')

    nm = input().split()

    n = int(nm[0])
    m = int(nm[1])

    c = list(map(int, input().rstrip().split()))

    result = flatlandSpaceStations(n, c)

    fptr.write(str(result) + '\n')

    fptr.close()
```
