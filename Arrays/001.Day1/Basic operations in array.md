# Java DSA – Basic Array Operations

This document covers 15 important array operations in Java with explanations, logic, programs, sample outputs and time complexities.

## 1. Insertion at Beginning

**Concept:**

Inserting an element at the beginning means adding a new element at index 0.

**Logic:**
1. Create an array with extra capacity.
2. Shift all existing elements one position to the right.
3. Insert the new element at index 0.
4. Increase the logical size.

**Program:**

```java
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {

        int[] arr = new int[6];
        arr[0] = 10;
        arr[1] = 20;
        arr[2] = 30;

        int size = 3;
        int element = 5;

        for (int i = size; i > 0; i--) {
            arr[i] = arr[i - 1];
        }

        arr[0] = element;
        size++;

        System.out.println(Arrays.toString(
            Arrays.copyOf(arr, size)));
    }
}
```

**Output:**
```text
[5, 10, 20, 30]
```

**Time Complexity:** O(n)

---

## 2. Insertion at End

**Concept:**

Adding a new element at the last position of an array.

**Logic:**
1. Check whether the array has available capacity.
2. Insert the element at the current size index.
3. Increase the size.

**Program:**

```java
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {

        int[] arr = new int[5];

        arr[0] = 10;
        arr[1] = 20;
        arr[2] = 30;

        int size = 3;
        int element = 40;

        arr[size] = element;
        size++;

        System.out.println(Arrays.toString(
            Arrays.copyOf(arr, size)));
    }
}
```

**Output:**
```text
[10, 20, 30, 40]
```

**Time Complexity:** O(1)

---

## 3. Insertion at a Specific Position

**Concept:**

Inserting an element at a particular index by shifting existing elements to the right.

**Logic:**
1. Specify the insertion position.
2. Shift elements from the end towards the right.
3. Insert the new element at the given position.
4. Increase the size.

**Program:**

```java
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {

        int[] arr = new int[6];

        arr[0] = 10;
        arr[1] = 20;
        arr[2] = 30;

        int size = 3;
        int position = 1;
        int element = 15;

        for (int i = size; i > position; i--) {
            arr[i] = arr[i - 1];
        }

        arr[position] = element;
        size++;

        System.out.println(Arrays.toString(
            Arrays.copyOf(arr, size)));
    }
}
```

**Output:**
```text
[10, 15, 20, 30]
```

**Time Complexity:** O(n)

**Note:** Position here is a zero-based index.

---

## 4. Deletion from Beginning

**Concept:**

Deleting the first element and shifting the remaining elements one position to the left.

**Logic:**
1. Start from index 0.
2. Shift each next element one position left.
3. Decrease the size.

**Program:**

```java
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {

        int[] arr = {10, 20, 30, 40, 50};
        int size = arr.length;

        for (int i = 0; i < size - 1; i++) {
            arr[i] = arr[i + 1];
        }

        size--;

        System.out.println(Arrays.toString(
            Arrays.copyOf(arr, size)));
    }
}
```

**Output:**
```text
[20, 30, 40, 50]
```

**Time Complexity:** O(n)

---

## 5. Deletion from End

**Concept:**

Removing the last element from an array.

**Logic:**
1. Check whether the array is empty.
2. Decrease the logical size by one.
3. No shifting is required.

**Program:**

```java
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {

        int[] arr = {10, 20, 30, 40, 50};

        int size = arr.length;

        size--;

        System.out.println(Arrays.toString(
            Arrays.copyOf(arr, size)));
    }
}
```

**Output:**
```text
[10, 20, 30, 40]
```

**Time Complexity:** O(1)

---

## 6. Deletion from a Specific Position

**Concept:**

Deleting an element at a particular index by shifting the remaining elements to the left.

**Logic:**
1. Identify the deletion position.
2. Shift all subsequent elements one position left.
3. Decrease the size.

**Program:**

```java
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {

        int[] arr = {10, 20, 30, 40, 50};

        int size = arr.length;
        int position = 2;

        for (int i = position; i < size - 1; i++) {
            arr[i] = arr[i + 1];
        }

        size--;

        System.out.println(Arrays.toString(
            Arrays.copyOf(arr, size)));
    }
}
```

**Output:**
```text
[10, 20, 40, 50]
```

**Time Complexity:** O(n)

---

## 7. Updating an Element

**Concept:**

Replacing an existing array element with a new value using its index.

**Logic:**
1. Identify the index.
2. Assign the new value to that index.

**Program:**

```java
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {

        int[] arr = {10, 20, 30, 40, 50};

        int index = 2;
        int newValue = 100;

        arr[index] = newValue;

        System.out.println(Arrays.toString(arr));
    }
}
```

**Output:**
```text
[10, 20, 100, 40, 50]
```

**Time Complexity:** O(1)

---

## 8. Linear Search

**Concept:**

Linear search checks each element one by one until the required element is found.

**Logic:**
1. Start from index 0.
2. Compare each element with the target.
3. If matched, return the index.
4. If no match is found, return -1.

**Program:**

```java
public class Main {
    public static void main(String[] args) {

        int[] arr = {10, 20, 30, 40, 50};

        int target = 30;
        int position = -1;

        for (int i = 0; i < arr.length; i++) {

            if (arr[i] == target) {
                position = i;
                break;
            }
        }

        if (position != -1) {
            System.out.println("Element found at index: " + position);
        } else {
            System.out.println("Element not found");
        }
    }
}
```

**Output:**
```text
Element found at index: 2
```

**Time Complexity:** O(n)

**Space Complexity:** O(1)

---

## 9. Finding Duplicate Elements

**Concept:**

Finding elements that appear more than once in an array.

**Logic:**
1. Use two nested loops.
2. Compare each element with the elements after it.
3. If two elements are equal, print the duplicate.
4. Avoid printing the same duplicate more than once.

**Program:**

```java
public class Main {
    public static void main(String[] args) {

        int[] arr = {10, 20, 30, 20, 40, 10};

        for (int i = 0; i < arr.length; i++) {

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

            for (int j = i + 1; j < arr.length; j++) {

                if (arr[i] == arr[j]) {
                    System.out.println(arr[i]);
                    break;
                }
            }
        }
    }
}
```

**Output:**
```text
10
20
```

**Time Complexity:** O(n²)

**Space Complexity:** O(1)

---

## 10. Removing Duplicates

**Concept:**

Removing repeated elements and keeping only unique elements.

**Logic:**
1. Create a new array.
2. Traverse the original array.
3. Check whether the current element already exists in the new array.
4. If it does not exist, insert it.
5. Print the unique elements.

**Program:**

```java
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {

        int[] arr = {10, 20, 30, 20, 40, 10};

        int[] result = new int[arr.length];
        int size = 0;

        for (int i = 0; i < arr.length; i++) {

            boolean found = false;

            for (int j = 0; j < size; j++) {

                if (arr[i] == result[j]) {
                    found = true;
                    break;
                }
            }

            if (!found) {
                result[size] = arr[i];
                size++;
            }
        }

        System.out.println(Arrays.toString(
            Arrays.copyOf(result, size)));
    }
}
```

**Output:**
```text
[10, 20, 30, 40]
```

**Time Complexity:** O(n²)

**Space Complexity:** O(n)

---

## 11. Merging Two Arrays

**Concept:**

Combining two arrays into a single array.

**Logic:**
1. Create a new array with the combined length.
2. Copy the first array elements.
3. Copy the second array elements after the first array.
4. Print the merged array.

**Program:**

```java
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {

        int[] arr1 = {10, 20, 30};
        int[] arr2 = {40, 50, 60};

        int[] result = new int[arr1.length + arr2.length];

        for (int i = 0; i < arr1.length; i++) {
            result[i] = arr1[i];
        }

        for (int i = 0; i < arr2.length; i++) {
            result[arr1.length + i] = arr2[i];
        }

        System.out.println(Arrays.toString(result));
    }
}
```

**Output:**
```text
[10, 20, 30, 40, 50, 60]
```

**Time Complexity:** O(n + m)

**Space Complexity:** O(n + m)

---

## 12. Comparing Two Arrays

**Concept:**

Checking whether two arrays contain the same elements in the same order.

**Logic:**
1. Compare the lengths.
2. If lengths are different, arrays are not equal.
3. Compare corresponding elements.
4. If all elements match, arrays are equal.

**Program:**

```java
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {

        int[] arr1 = {10, 20, 30};
        int[] arr2 = {10, 20, 30};

        boolean equal = true;

        if (arr1.length != arr2.length) {
            equal = false;
        } else {

            for (int i = 0; i < arr1.length; i++) {

                if (arr1[i] != arr2[i]) {
                    equal = false;
                    break;
                }
            }
        }

        if (equal) {
            System.out.println("Arrays are equal");
        } else {
            System.out.println("Arrays are not equal");
        }

        // Alternative:
        System.out.println(Arrays.equals(arr1, arr2));
    }
}
```

**Output:**
```text
Arrays are equal
true
```

**Time Complexity:** O(n)

**Space Complexity:** O(1)

---

## 13. Copying Arrays

**Concept:**

Copying all elements from one array into another array.

**Logic:**
1. Create a new array with the same length.
2. Traverse the original array.
3. Copy each element into the new array.

**Program:**

```java
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {

        int[] arr1 = {10, 20, 30, 40, 50};

        int[] arr2 = new int[arr1.length];

        for (int i = 0; i < arr1.length; i++) {
            arr2[i] = arr1[i];
        }

        System.out.println("Original: " + Arrays.toString(arr1));
        System.out.println("Copied: " + Arrays.toString(arr2));
    }
}
```

**Output:**
```text
Original: [10, 20, 30, 40, 50]
Copied: [10, 20, 30, 40, 50]
```

**Time Complexity:** O(n)

**Space Complexity:** O(n)

**Alternative methods:**

```java
int[] arr2 = Arrays.copyOf(arr1, arr1.length);
```

```java
int[] arr2 = arr1.clone();
```

---

## 14. Left Rotation

**Concept:**

Left rotation moves the first element to the last position and shifts the remaining elements to the left.

**Example:**

Before:
```text
[10, 20, 30, 40, 50]
```

After one left rotation:
```text
[20, 30, 40, 50, 10]
```

**Logic:**
1. Store the first element in a temporary variable.
2. Shift all elements one position to the left.
3. Place the temporary element at the last position.

**Program:**

```java
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {

        int[] arr = {10, 20, 30, 40, 50};

        int first = arr[0];

        for (int i = 0; i < arr.length - 1; i++) {
            arr[i] = arr[i + 1];
        }

        arr[arr.length - 1] = first;

        System.out.println(Arrays.toString(arr));
    }
}
```

**Output:**
```text
[20, 30, 40, 50, 10]
```

**Time Complexity:** O(n)

**Space Complexity:** O(1)

---

## 15. Right Rotation

**Concept:**

Right rotation moves the last element to the first position and shifts all remaining elements to the right.

**Example:**

Before:
```text
[10, 20, 30, 40, 50]
```

After one right rotation:
```text
[50, 10, 20, 30, 40]
```

**Logic:**
1. Store the last element in a temporary variable.
2. Shift all elements one position to the right.
3. Place the temporary element at index 0.

**Program:**

```java
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {

        int[] arr = {10, 20, 30, 40, 50};

        int last = arr[arr.length - 1];

        for (int i = arr.length - 1; i > 0; i--) {
            arr[i] = arr[i - 1];
        }

        arr[0] = last;

        System.out.println(Arrays.toString(arr));
    }
}
```

**Output:**
```text
[50, 10, 20, 30, 40]
```

**Time Complexity:** O(n)

**Space Complexity:** O(1)

---

# Summary – Array Operations Complexity

| No. | Operation | Time Complexity |
|---:|---|---|
| 1 | Insertion at beginning | O(n) |
| 2 | Insertion at end | O(1)* |
| 3 | Insertion at specific position | O(n) |
| 4 | Deletion from beginning | O(n) |
| 5 | Deletion from end | O(1) |
| 6 | Deletion from specific position | O(n) |
| 7 | Updating an element | O(1) |
| 8 | Linear Search | O(n) |
| 9 | Finding duplicates | O(n²) |
| 10 | Removing duplicates | O(n²) |
| 11 | Merging two arrays | O(n + m) |
| 12 | Comparing two arrays | O(n) |
| 13 | Copying arrays | O(n) |
| 14 | Left rotation | O(n) |
| 15 | Right rotation | O(n) |

*Insertion at the end is O(1) when unused capacity is available. Resizing, if required, takes O(n).*

# Important Interview Points

1. Array indexing starts from 0.
2. Array size is fixed in Java.
3. Accessing an element by index takes O(1).
4. Insertion and deletion in the middle require shifting.
5. Linear search works on both sorted and unsorted arrays.
6. Binary search requires sorted data.
7. Array rotation can be optimized using the reversal algorithm.
8. `Arrays.equals()` compares array contents, whereas `==` compares array references.

# Practice Instructions

For every program:

- Understand the logic first.
- Perform a dry run.
- Write the code without looking at the solution.
- Test with different inputs.
- Calculate time and space complexity.
- Try optimizing the solution.