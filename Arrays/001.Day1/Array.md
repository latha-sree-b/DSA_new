# 1. Arrays in Java

## 1.1 What is an Array?

An **array** is a linear data structure that stores multiple elements of the same data type in a single variable.

Each element is stored at a specific index, starting from index `0`.

### Example

```java
int[] arr = {10, 20, 30, 40, 50};
```

| Index | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| Value | 10 | 20 | 30 | 40 | 50 |

To access an element:

```java
System.out.println(arr[2]); // 30
```

## 1.2 Features of Arrays

1. **Fixed Size:** Once an array is created, its size cannot be changed.
2. **Same Data Type:** Stores elements of the same declared type.
3. **Indexed:** Elements are accessed using index positions starting from 0.
4. **Contiguous Memory:** Array elements are stored in consecutive memory locations in typical array implementations.
5. **Fast Access:** Elements can be accessed directly using their index in O(1) time.
6. **Allows Duplicates:** Multiple elements can have the same value.

## 1.3 How to Declare and Initialize an Array

### Declaration

```java
int[] arr;
```

### Initialization

```java
arr = new int[5];
```

### Declaration and Initialization Together

```java
int[] arr = {10, 20, 30, 40, 50};
```

### Accessing Elements

```java
System.out.println(arr[0]); // 10
System.out.println(arr[1]); // 20
```

### Updating an Element

```java
arr[1] = 100;
```

### Traversing an Array

```java
public class Main {
    public static void main(String[] args) {

        int[] arr = {10, 20, 30, 40, 50};

        for (int i = 0; i < arr.length; i++) {
            System.out.println(arr[i]);
        }
    }
}
```

**Output:**
```text
10
20
30
40
50
```

## 1.4 Time and Space Complexity

| Operation | Time Complexity |
|---|---|
| Access by index | O(1) |
| Linear Search | O(n) |
| Insert at end (if space exists) | O(1) |
| Insert at middle | O(n) |
| Delete from middle | O(n) |
| Traversal | O(n) |
| Update by index | O(1) |

**Space Complexity:** O(n) for an array containing n elements.

Note: Insertion and deletion may require shifting elements. Java arrays also have fixed capacity.

## 1.5 Advantages of Arrays

- Fast access using index.
- Easy to implement and understand.
- Efficient for storing fixed-size data.
- Useful for sorting and searching algorithms.
- Less overhead compared to many dynamic data structures.

## 1.6 Disadvantages of Arrays

- Fixed size.
- Insertion and deletion in the middle are time-consuming.
- Can lead to unused allocated space.
- Stores elements of the declared type.

## 1.7 Real-World Applications

- Storing student marks.
- Maintaining employee IDs.
- Storing player scores.
- Representing matrices.
- Implementing searching and sorting algorithms.
- Storing coordinates and numerical data.

## 1.8 Common Pitfalls

1. **ArrayIndexOutOfBoundsException:** Accessing an invalid index.
2. **Off-by-one Error:** Using an incorrect loop condition.
3. **Empty Array:** Not handling arrays with zero elements.
4. **Duplicate Elements:** Assuming every element is unique.
5. **Incorrect Array Length:** Confusing the last index with the array length.

Example:

```java
int[] arr = {10, 20, 30};

// Valid index: 0, 1, 2
System.out.println(arr[3]); // Exception
```

## 1.9 Optimization

Java arrays have a fixed size. If we need a resizable collection, we can use `ArrayList`.

```java
import java.util.ArrayList;

public class Main {
    public static void main(String[] args) {

        ArrayList<Integer> list = new ArrayList<>();

        list.add(10);
        list.add(20);
        list.add(30);

        System.out.println(list);
    }
}
```

**Array vs ArrayList**

| Array | ArrayList |
|---|---|
| Fixed size | Dynamic size |
| Can store primitives directly | Stores objects (uses wrapper classes for primitives) |
| Uses `length` | Uses `size()` |
| Faster with less overhead | Provides built-in methods |
| Can store primitives and objects | Stores objects |

## 1.10 Key Takeaways

- Arrays store multiple elements of the same declared type.
- Indexing starts from 0.
- Array size is fixed after creation.
- Accessing elements takes O(1).
- Searching takes O(n) using linear search.
- Insertion and deletion in the middle take O(n).
- Use ArrayList when dynamic resizing is required.

---

# 1.11 Interview Questions and Answers

### Level 1 – Easy

**Q1. What is an array?**

An array is a linear data structure that stores multiple elements of the same data type in indexed positions.

**Q2. How do you initialize an array in Java?**

```java
int[] arr = {10, 20, 30, 40};
```

**Q3. What is the starting index of an array?**

The starting index is 0.

**Q4. Can we change the size of an array after creation?**

No. Java arrays have a fixed size once created.

**Q5. What happens when we access an invalid index?**

Java throws `ArrayIndexOutOfBoundsException`.

### Level 2 – Medium

**Q6. How do you find the maximum element in an unsorted array?**

**Logic:**
1. Assume the first element is maximum.
2. Traverse the remaining elements.
3. Compare each element with the current maximum.
4. Update maximum if a larger element is found.

**Q7. How do you find the minimum element in an array?**

**Logic:**
1. Assume the first element is minimum.
2. Traverse the array.
3. Compare each element with minimum.
4. Update minimum if a smaller element is found.

**Q8. How do you reverse an array?**

**Logic:**
1. Initialize two pointers: `start = 0` and `end = arr.length - 1`.
2. Swap the elements at both pointers.
3. Increment start and decrement end.
4. Repeat until start becomes greater than or equal to end.

**Q9. What is the difference between an array and ArrayList?**

An array has a fixed size, whereas ArrayList can dynamically increase or decrease its size.

### Level 3 – Hard

**Q10. How do you find a missing number in an array containing numbers from 1 to n?**

**Logic:**
1. Calculate the expected sum using `n * (n + 1) / 2`.
2. Calculate the actual sum of array elements.
3. Subtract actual sum from expected sum.
4. The difference is the missing number.

**Formula:**

`Missing Number = Expected Sum - Actual Sum`

**Q11. How do you move all zeros to the end while maintaining the order of non-zero elements?**

**Logic:**
1. Create a pointer `index = 0`.
2. Traverse the array.
3. Whenever a non-zero element is found, place it at `arr[index]`.
4. Increment index.
5. After traversal, fill the remaining positions with zero.

**Example:**

Input:
```text
[0, 1, 0, 3, 12]
```

Output:
```text
[1, 3, 12, 0, 0]
```

**Time Complexity:** O(n)

**Space Complexity:** O(1)

---

## 1.12 Interview Answering Tips

1. Explain why you are choosing an array.
2. Mention whether the array is sorted or unsorted.
3. Discuss edge cases such as an empty array and a single-element array.
4. Explain your logic before writing code.
5. Mention time and space complexity.
6. Consider duplicate values and negative numbers where relevant.