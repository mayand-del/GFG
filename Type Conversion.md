## 01. Type Conversion

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/type-conversion--151956/1?selectedLang=java)

### Problem Description

**Task:** Given a double value d, typecast it to an integer value and print it.

#### Examples

##### Example 1

- **Input:**
```text
d = 10.23
```
- **Output:**
```text
10
```
- **Explanation:** The integer value of 10.23 is 10

##### Example 2

- **Input:**
```text
d = 19.1
```
- **Output:**
```text
19
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(1)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-01 22:47:38
- **Status:** Correct
- **Marks:** 1

```java
import java.io.*;
import java.util.*;

class GFG {
    public static void main(String args[]) {
        Scanner sc = new Scanner(System.in);
        double d = sc.nextDouble();
       System.out.println((int) d);
    }
}
```

*Generated on: 01/12/2026, 22:48:10*