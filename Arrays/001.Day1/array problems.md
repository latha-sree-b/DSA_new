# Java DSA – Array Problems (User Input)

This README contains important array programming questions using Java. All programs accept input from the user using the `Scanner` class.

## 1. Find Sum of Array Elements

**Problem:** Find the sum of all elements in an array.

**Logic:**
1. Read the array size.
2. Read array elements.
3. Initialize sum = 0.
4. Add every element to sum.
5. Print the result.

**Program:**

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        System.out.print("Enter array size: ");
        int n = sc.nextInt();

        int[] arr = new int[n];

        System.out.println("Enter array elements:");

        for (int i = 0; i < n; i++) {
            arr[i] = sc.nextInt();
        }

        int sum = 0;

        for (int i = 0; i < n; i++) {
            sum += arr[i];
        }

        System.out.println("Sum = " + sum);
        sc.close();
    }
}
```

**Sample Input:**
```text
5
10 20 30 40 50
```

**Output:**
```text
Sum = 150
```

**Time Complexity:** O(n)

**Space Complexity:** O(n)

---

## 2. Find Maximum Element

**Problem:** Find the largest element in an array.

**Logic:**
1. Assume the first element is maximum.
2. Compare every element with maximum.
3. Update maximum if a larger element is found.

**Program:**

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        int n = sc.nextInt();
        int[] arr = new int[n];

        for (int i = 0; i < n; i++) {
            arr[i] = sc.nextInt();
        }

        int max = arr[0];

        for (int i = 1; i < n; i++) {
            if (arr[i] > max) {
                max = arr[i];
            }
        }

        System.out.println("Maximum = " + max);
        sc.close();
    }
}
```

**Sample Input:**
```text
5
10 50 20 80 30
```

**Output:**
```text
Maximum = 80
```

**Time Complexity:** O(n)

**Space Complexity:** O(n)

---

## 3. Find Minimum Element

**Problem:** Find the smallest element in an array.

**Logic:**
1. Assume the first element is minimum.
2. Compare all remaining elements.
3. Update minimum when a smaller element is found.

**Program:**

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        int n = sc.nextInt();
        int[] arr = new int[n];

        for (int i = 0; i < n; i++) {
            arr[i] = sc.nextInt();
        }

        int min = arr[0];

        for (int i = 1; i < n; i++) {
            if (arr[i] < min) {
                min = arr[i];
            }
        }

        System.out.println("Minimum = " + min);
        sc.close();
    }
}
```

**Sample Input:**
```text
5
10 50 20 5 30
```

**Output:**
```text
Minimum = 5
```

**Time Complexity:** O(n)

**Space Complexity:** O(n)

---

## 4. Find Second Largest Element

**Problem:** Find the second largest distinct element in an array.

**Logic:**
1. Initialize largest and secondLargest with `Integer.MIN_VALUE`.
2. Traverse the array.
3. If the current element is greater than largest, update both values.
4. Otherwise, if it is smaller than largest but greater than secondLargest, update secondLargest.
5. Print secondLargest if it exists.

**Program:**

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        int n = sc.nextInt();

        if (n < 2) {
            System.out.println("Second largest does not exist");
            sc.close();
            return;
        }

        int[] arr = new int[n];

        for (int i = 0; i < n; i++) {
            arr[i] = sc.nextInt();
        }

        int largest = Integer.MIN_VALUE;
        int secondLargest = Integer.MIN_VALUE;

        for (int i = 0; i < n; i++) {

            if (arr[i] > largest) {
                secondLargest = largest;
                largest = arr[i];
            }
            else if (arr[i] < largest &&
                     arr[i] > secondLargest) {
                secondLargest = arr[i];
            }
        }

        if (secondLargest == Integer.MIN_VALUE) {
            System.out.println("Second largest does not exist");
        } else {
            System.out.println("Second Largest = " + secondLargest);
        }

        sc.close();
    }
}
```

**Sample Input:**
```text
5
10 50 20 80 30
```

**Output:**
```text
Second Largest = 50
```

**Time Complexity:** O(n)

**Space Complexity:** O(n)

---

## 5. Reverse an Array

**Problem:** Reverse the elements of an array.

**Logic:**
1. Initialize start = 0.
2. Initialize end = n - 1.
3. Swap the elements at start and end.
4. Increment start and decrement end.
5. Repeat until start is greater than or equal to end.

**Program:**

```java
import java.util.Scanner;
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        int n = sc.nextInt();
        int[] arr = new int[n];

        for (int i = 0; i < n; i++) {
            arr[i] = sc.nextInt();
        }

        int start = 0;
        int end = n - 1;

        while (start < end) {

            int temp = arr[start];
            arr[start] = arr[end];
            arr[end] = temp;

            start++;
            end--;
        }

        System.out.println(Arrays.toString(arr));
        sc.close();
    }
}
```

**Sample Input:**
```text
5
10 20 30 40 50
```

**Output:**
```text
[50, 40, 30, 20, 10]
```

**Time Complexity:** O(n)

**Space Complexity:** O(n) for input array; O(1) auxiliary space.

---

## 6. Check Whether Array Is Sorted

**Problem:** Check whether an array is sorted in ascending order.

**Logic:**
1. Traverse the array from index 1.
2. Compare the current element with the previous element.
3. If the current element is smaller, the array is not sorted.
4. Otherwise, the array is sorted.

**Program:**

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        int n = sc.nextInt();
        int[] arr = new int[n];

        for (int i = 0; i < n; i++) {
            arr[i] = sc.nextInt();
        }

        boolean sorted = true;

        for (int i = 1; i < n; i++) {

            if (arr[i] < arr[i - 1]) {
                sorted = false;
                break;
            }
        }

        if (sorted) {
            System.out.println("Array is sorted");
        } else {
            System.out.println("Array is not sorted");
        }

        sc.close();
    }
}
```

**Sample Input:**
```text
5
10 20 30 40 50
```

**Output:**
```text
Array is sorted
```

**Time Complexity:** O(n)

**Space Complexity:** O(n)

---

## 7. Linear Search

**Problem:** Search for a given element in an array.

**Logic:**
1. Read the target element.
2. Traverse the array.
3. Compare each element with the target.
4. If matched, print its index.
5. Otherwise, print not found.

**Program:**

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        int n = sc.nextInt();
        int[] arr = new int[n];

        for (int i = 0; i < n; i++) {
            arr[i] = sc.nextInt();
        }

        int target = sc.nextInt();
        int position = -1;

        for (int i = 0; i < n; i++) {

            if (arr[i] == target) {
                position = i;
                break;
            }
        }

        if (position != -1) {
            System.out.println("Element found at index " + position);
        } else {
            System.out.println("Element not found");
        }

        sc.close();
    }
}
```

**Sample Input:**
```text
5
10 20 30 40 50
30
```

**Output:**
```text
Element found at index 2
```

**Time Complexity:** O(n)

**Space Complexity:** O(n)

---

## 8. Count Even and Odd Numbers

**Problem:** Count how many even and odd elements are present in an array.

**Logic:**
1. Initialize even and odd counters to zero.
2. Traverse the array.
3. If the element is divisible by 2, increment even.
4. Otherwise, increment odd.

**Program:**

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        int n = sc.nextInt();
        int[] arr = new int[n];

        for (int i = 0; i < n; i++) {
            arr[i] = sc.nextInt();
        }

        int even = 0;
        int odd = 0;

        for (int i = 0; i < n; i++) {

            if (arr[i] % 2 == 0) {
                even++;
            } else {
                odd++;
            }
        }

        System.out.println("Even = " + even);
        System.out.println("Odd = " + odd);

        sc.close();
    }
}
```

**Sample Input:**
```text
5
10 15 20 25 30
```

**Output:**
```text
Even = 3
Odd = 2
```

**Time Complexity:** O(n)

**Space Complexity:** O(n)

---

## 9. Find Missing Number

**Problem:** An array contains distinct numbers from 1 to n, with one number missing. Find the missing number.

**Logic:**
1. Calculate the expected sum from 1 to n.
2. Calculate the actual array sum.
3. Subtract actual sum from expected sum.

**Program:**

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        int n = sc.nextInt();
        int[] arr = new int[n - 1];

        long sum = 0;

        for (int i = 0; i < n - 1; i++) {
            arr[i] = sc.nextInt();
            sum += arr[i];
        }

        long expectedSum = (long) n * (n + 1) / 2;

        long missing = expectedSum - sum;

        System.out.println("Missing Number = " + missing);

        sc.close();
    }
}
```

**Sample Input:**
```text
5
1 2 4 5
```

**Output:**
```text
Missing Number = 3
```

**Time Complexity:** O(n)

**Space Complexity:** O(n) for input array.

---

## 10. Find Duplicate Elements

**Problem:** Find duplicate elements in an array.

**Logic:**
1. Use two nested loops.
2. Compare every element with the remaining elements.
3. If two elements are equal, identify the duplicate.
4. Avoid printing the same duplicate multiple times.

**Program:**

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        int n = sc.nextInt();
        int[] arr = new int[n];

        for (int i = 0; i < n; i++) {
            arr[i] = sc.nextInt();
        }

        for (int i = 0; i < n; i++) {

            boolean alreadyPrinted = false;

            for (int k = 0; k < i; k++) {
                if (arr[k] == arr[i]) {
                    alreadyPrinted = true;
                    break;
                }
            }

            if (alreadyPrinted) {
                continue;
            }

            for (int j = i + 1; j < n; j++) {

                if (arr[i] == arr[j]) {
                    System.out.println(arr[i]);
                    break;
                }
            }
        }

        sc.close();
    }
}
```

**Sample Input:**
```text
6
10 20 30 20 40 10
```

**Output:**
```text
10
20
```

**Time Complexity:** O(n²)

**Space Complexity:** O(n) for input array; O(1) auxiliary space.

---

## 11. Move All Zeros to End

**Problem:** Move all zero elements to the end without changing the order of non-zero elements.

**Logic:**
1. Initialize index = 0.
2. Traverse the array.
3. If the element is non-zero, place it at arr[index].
4. Increment index.
5. Fill remaining positions with zeros.

**Program:**

```java
import java.util.Scanner;
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        int n = sc.nextInt();
        int[] arr = new int[n];

        for (int i = 0; i < n; i++) {
            arr[i] = sc.nextInt();
        }

        int index = 0;

        for (int i = 0; i < n; i++) {

            if (arr[i] != 0) {
                arr[index] = arr[i];
                index++;
            }
        }

        while (index < n) {
            arr[index] = 0;
            index++;
        }

        System.out.println(Arrays.toString(arr));

        sc.close();
    }
}
```

**Sample Input:**
```text
5
0 1 0 3 12
```

**Output:**
```text
[1, 3, 12, 0, 0]
```

**Time Complexity:** O(n)

**Space Complexity:** O(n) for input array; O(1) auxiliary space.

---

## 12. Left Rotate Array by One Position

**Problem:** Move the first element to the last position.

**Logic:**
1. Store the first element in a temporary variable.
2. Shift all elements to the left.
3. Place the temporary element at the last index.

**Program:**

```java
import java.util.Scanner;
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        int n = sc.nextInt();
        int[] arr = new int[n];

        for (int i = 0; i < n; i++) {
            arr[i] = sc.nextInt();
        }

        if (n > 0) {

            int first = arr[0];

            for (int i = 0; i < n - 1; i++) {
                arr[i] = arr[i + 1];
            }

            arr[n - 1] = first;
        }

        System.out.println(Arrays.toString(arr));

        sc.close();
    }
}
```

**Sample Input:**
```text
5
10 20 30 40 50
```

**Output:**
```text
[20, 30, 40, 50, 10]
```

**Time Complexity:** O(n)

**Space Complexity:** O(n) for input array; O(1) auxiliary space.

---

## 13. Right Rotate Array by One Position

**Problem:** Move the last element to the first position.

**Logic:**
1. Store the last element.
2. Shift all elements to the right.
3. Place the last element at index 0.

**Program:**

```java
import java.util.Scanner;
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        int n = sc.nextInt();
        int[] arr = new int[n];

        for (int i = 0; i < n; i++) {
            arr[i] = sc.nextInt();
        }

        if (n > 0) {

            int last = arr[n - 1];

            for (int i = n - 1; i > 0; i--) {
                arr[i] = arr[i - 1];
            }

            arr[0] = last;
        }

        System.out.println(Arrays.toString(arr));

        sc.close();
    }
}
```

**Sample Input:**
```text
5
10 20 30 40 50
```

**Output:**
```text
[50, 10, 20, 30, 40]
```

**Time Complexity:** O(n)

**Space Complexity:** O(n) for input array; O(1) auxiliary space.

---

## 14. Merge Two Arrays

**Problem:** Combine two arrays into one array.

**Logic:**
1. Read two array sizes.
2. Read elements of both arrays.
3. Create a new array with combined size.
4. Copy elements from the first array.
5. Copy elements from the second array.

**Program:**

```java
import java.util.Scanner;
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        int n = sc.nextInt();
        int[] arr1 = new int[n];

        for (int i = 0; i < n; i++) {
            arr1[i] = sc.nextInt();
        }

        int m = sc.nextInt();
        int[] arr2 = new int[m];

        for (int i = 0; i < m; i++) {
            arr2[i] = sc.nextInt();
        }

        int[] result = new int[n + m];

        for (int i = 0; i < n; i++) {
            result[i] = arr1[i];
        }

        for (int i = 0; i < m; i++) {
            result[n + i] = arr2[i];
        }

        System.out.println(Arrays.toString(result));

        sc.close();
    }
}
```

**Sample Input:**
```text
3
10 20 30
3
40 50 60
```

**Output:**
```text
[10, 20, 30, 40, 50, 60]
```

**Time Complexity:** O(n + m)

**Space Complexity:** O(n + m)

---

## 15. Find Common Elements in Two Arrays

**Problem:** Find the elements that are present in both arrays. Print each common value only once.

**Logic:**
1. Read two arrays.
2. Traverse the first array.
3. Check whether each element exists in the second array.
4. Avoid printing an element more than once.
5. Print the common elements.

**Program:**

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        int n = sc.nextInt();
        int[] arr1 = new int[n];

        for (int i = 0; i < n; i++) {
            arr1[i] = sc.nextInt();
        }

        int m = sc.nextInt();
        int[] arr2 = new int[m];

        for (int i = 0; i < m; i++) {
            arr2[i] = sc.nextInt();
        }

        for (int i = 0; i < n; i++) {

            boolean alreadyPrinted = false;

            for (int k = 0; k < i; k++) {
                if (arr1[k] == arr1[i]) {
                    alreadyPrinted = true;
                    break;
                }
            }

            if (alreadyPrinted) {
                continue;
            }

            for (int j = 0; j < m; j++) {

                if (arr1[i] == arr2[j]) {
                    System.out.println(arr1[i]);
                    break;
                }
            }
        }

        sc.close();
    }
}
```

**Sample Input:**
```text
5
10 20 30 40 50
4
20 40 60 80
```

**Output:**
```text
20
40
```

**Time Complexity:** O(n × m + n²)

**Space Complexity:** O(n + m) for input arrays; O(1) auxiliary space.

---

# Array Problems – Complexity Summary

| No. | Problem | Time Complexity |
|---:|---|---|
| 1 | Sum of elements | O(n) |
| 2 | Maximum element | O(n) |
| 3 | Minimum element | O(n) |
| 4 | Second largest | O(n) |
| 5 | Reverse array | O(n) |
| 6 | Check sorted array | O(n) |
| 7 | Linear search | O(n) |
| 8 | Count even and odd | O(n) |
| 9 | Missing number | O(n) |
| 10 | Find duplicates | O(n²) |
| 11 | Move zeros to end | O(n) |
| 12 | Left rotation | O(n) |
| 13 | Right rotation | O(n) |
| 14 | Merge arrays | O(n + m) |
| 15 | Common elements | O(n × m + n²) |

**Note:** Space complexity includes the input arrays. Auxiliary space refers to extra memory used by the algorithm.

# Important Practice Instructions

1. Try every program without copying.
2. Understand each loop and condition.
3. Perform a dry run using sample input.
4. Test with negative numbers, duplicates and zeros.
5. Handle empty arrays and single-element arrays.
6. Try optimizing the brute-force solutions.

**Next Topics to Learn:**
- Two Pointers
- Sliding Window
- Prefix Sum
- Hashing
- Kadane's Algorithm
- Binary Search on Arrays