# The Time in Words

Given the time in numerals we may convert it into words, as shown below:

- $5:00 \rightarrow \text{five o' clock}$
- $5:01 \rightarrow \text{one minute past five}$
- $5:10 \rightarrow \text{ten minutes past five}$
- $5:15 \rightarrow \text{quarter past five}$
- $5:30 \rightarrow \text{half past five}$
- $5:40 \rightarrow \text{twenty minutes to six}$
- $5:45 \rightarrow \text{quarter to six}$
- $5:47 \rightarrow \text{thirteen minutes to six}$
- $5:28 \rightarrow \text{twenty eight minutes past five}$

At $\text{minutes} = 0$, use `o' clock`. For $1 \le \text{minutes} \le 30$, use `past`, and for $\text{minutes} > 30$ use `to`. Note the space between the apostrophe and `clock` in `o' clock`. Write a program which prints the time in words for the input given in the format described.

---

### Function Description
Complete the `timeInWords` function below.

`timeInWords` has the following parameter(s):
- `int h`: the hour of the day
- `int m`: the minutes after the hour

**Returns:**
- `string`: a time string as described.

---

### Input Format
- The first line contains $h$, the hours portion.
- The second line contains $m$, the minutes portion.

### Constraints
- $1 \le h \le 12$
- $0 \le m < 60$

---

### Sample Test Cases

#### Sample Input 0
```text
5
47
```

#### Sample Output 0
```text
thirteen minutes to six
```

#### Sample Input 1
```text
3
00
```

#### Sample Output 1
```text
three o' clock
```

#### Sample Input 2
```text
7
15
```

#### Sample Output 2
```text
quarter past seven
```

---

### Python 3 Solution

> **Ý tưởng:**
> - Tạo mảng `words` lưu cách đọc bằng tiếng Anh của các số từ $0$ đến $29$ (vì khi $m > 30$, số phút còn lại đến giờ tiếp theo là $60 - m < 30$).
> - Xử lý lần lượt các trường hợp đặc biệt và quy tắc nối chuỗi:
>   - `m == 0`: `"{hours} o' clock"`
>   - `m == 15`: `"quarter past {hours}"`
>   - `m == 30`: `"half past {hours}"`
>   - `m == 45`: `"quarter to {next_hour}"` (lưu ý nếu `h == 12` thì giờ tiếp theo là `1`, dùng `(h % 12) + 1`).
>   - `m == 1`: `"one
