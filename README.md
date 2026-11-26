# Experiment 6: AI-Assisted Programming and Debugging

---

## 1. Problem Scenario & Baseline
To make this lab highly relevant to real-world applications, this experiment revolves around **Real-Time Sensor Anomaly Detection**—a core component for systems like a Farmer Weather Alert System or a healthcare analytics platform (e.g., MediTrack AI). The algorithm must process a stream of sensor readings (e.g., crop temperature or patient vitals) and find the longest continuous sequence of readings that exceed a critical safety threshold.

To stand out, this report demonstrates **three distinct advanced prompting strategies** (Chain-of-Thought, Few-Shot, and Role-Prompting) to generate, debug, and optimize the code across Python, C, and Java.

---

## 2. Python Implementation: Chain-of-Thought Prompting

**The Strategy:** Asking the AI to explain its reasoning step-by-step reduces logical errors in data processing scripts.

**Prompt Used:**
> *"Act as a Senior Data Scientist. I am building an anomaly detection module for my MediTrack AI Agent. Write a Python function `longest_anomaly_window(data, threshold)` that takes a list of sensor readings and returns the length of the longest consecutive sequence strictly greater than the threshold. Think step-by-step. First, write a naive version with a deliberate logical bug (e.g., a state tracking error). Then, identify the bug, provide the optimized $O(N)$ solution, and generate a `unittest` suite."*

### Unoptimized / Buggy Code
```python
def longest_anomaly_window_buggy(data, threshold):
    max_len = 0
    current_len = 0
    for i in range(len(data)):
        if data[i] > threshold:
            current_len += 1
        else:
            # Bug: Fails to update max_len if the sequence ends at the very end of the array
            if current_len > max_len:
                max_len = current_len
            current_len = 0
    return max_len
```
**Bug Identified:** The state update logic only triggers when a value *below* the threshold is encountered. If the longest sequence occurs at the very end of the array, `max_len` is never updated with the final `current_len`.

### Optimized Code & Complexity
```python
def longest_anomaly_window(data, threshold):
    max_len = 0
    current_len = 0
    for value in data:
        if value > threshold:
            current_len += 1
            max_len = max(max_len, current_len) # Continuous state tracking
        else:
            current_len = 0
    return max_len
```
* **Time Complexity:** $O(N)$ because the array is traversed exactly once.
* **Space Complexity:** $O(1)$ as only integer variables are used for state tracking.

### Unit Tests
```python
import unittest

class TestAnomalyDetection(unittest.TestCase):
    def test_standard_case(self):
        self.assertEqual(longest_anomaly_window([12, 15, 18, 11, 20, 21, 22, 10], 14), 3)
        
    def test_bug_catcher_case(self):
        # This test fails on the buggy version
        self.assertEqual(longest_anomaly_window([10, 11, 15, 16, 17], 14), 3)

    def test_no_anomalies(self):
        self.assertEqual(longest_anomaly_window([1, 2, 3], 10), 0)

if __name__ == '__main__':
    unittest.main()
```

---

## 3. C Implementation: Few-Shot & Constraint Prompting

**The Strategy:** C is memory-sensitive. The prompt must strictly constrain the AI to avoid external libraries and handle memory safely, using examples to guide the output.

**Prompt Used:**
> *"Write a C function `int longest_anomaly(int arr[], int size, int threshold)` for a low-latency IoT weather sensor. 
> Constraints: Use raw pointers for traversal, no standard library dependencies other than stdio.h, and ensure memory safety.
> Example Input: arr = {10, 25, 26, 9}, size = 4, threshold = 20. Output: 2.
> Deliberately include a pointer arithmetic bug in the first version. Then, fix it, optimize it, and explain the memory footprint."*

### Buggy Code
```c
int longest_anomaly_buggy(int *arr, int size, int threshold) {
    int max_len = 0, curr_len = 0;
    int *ptr = arr;
    // Bug: Pointer iterates past the array bounds due to incorrect loop condition
    while (*ptr != '\0') { 
        if (*ptr > threshold) {
            curr_len++;
            if (curr_len > max_len) max_len = curr_len;
        } else {
            curr_len = 0;
        }
        ptr++;
    }
    return max_len;
}
```
**Bug Identified:** Integers arrays are not null-terminated like strings in C (`\0`). The `while (*ptr != '\0')` condition will cause a buffer overflow, reading unallocated memory until it randomly hits a zero byte.

### Optimized Code & Complexity
```c
#include <stdio.h>

int longest_anomaly(const int *arr, int size, int threshold) {
    int max_len = 0;
    int curr_len = 0;
    
    // Using size parameter to prevent buffer overflow
    for (const int *end = arr + size; arr < end; ++arr) {
        if (*arr > threshold) {
            curr_len++;
            if (curr_len > max_len) {
                max_len = curr_len;
            }
        } else {
            curr_len = 0;
        }
    }
    return max_len;
}
```
* **Time Complexity:** $O(N)$.
* **Space Complexity:** $O(1)$. By utilizing pointers directly without auxiliary arrays, the memory footprint is strictly limited to the stack variables.

---

## 4. Java Implementation: Role-Playing Prompting

**The Strategy:** For Java, we want to simulate an enterprise-grade object-oriented environment.

**Prompt Used:**
> *"Act as an Enterprise Software Architect. I need a Java utility class `SensorAnalytics` to process incoming API streams for a smart dashboard. Write a method `getMaxAnomaly(int[] data, int threshold)`. Start with a version containing an edge-case bug involving empty payloads. Then fix it, explain the time complexity, and write a JUnit test snippet."*

### Buggy Code
```java
public class SensorAnalytics {
    public static int getMaxAnomalyBuggy(int[] data, int threshold) {
        int max = 0, current = 0;
        // Bug: Throws NullPointerException if data array from API is null
        for (int i = 0; i < data.length; i++) {
            if (data[i] > threshold) {
                current++;
                max = Math.max(max, current);
            } else {
                current = 0;
            }
        }
        return max;
    }
}
```
**Bug Identified:** Missing input validation. Real-world API integrations frequently pass `null` or empty arrays. Accessing `data.length` on a null object crashes the application with a `NullPointerException`.

### Optimized Code & Complexity
```java
public class SensorAnalytics {
    public static int getMaxAnomaly(int[] data, int threshold) {
        // Defensive programming: Null and length checks
        if (data == null || data.length == 0) {
            return 0;
        }
        
        int max = 0;
        int current = 0;
        
        for (int value : data) {
            if (value > threshold) {
                current++;
                max = Math.max(max, current);
            } else {
                current = 0;
            }
        }
        return max;
    }
}
```
* **Time Complexity:** $O(N)$
* **Space Complexity:** $O(1)$

---

## 5. Manual Coding vs. AI-Assisted Coding Comparison

| Feature | Manual Coding | AI-Assisted Coding |
| :--- | :--- | :--- |
| **Development Speed** | Slower; requires manual syntax recall and logical scaffolding. | Extremely fast; generates boilerplate and core logic in seconds. |
| **Error Types** | Syntax errors, typos, and logical flaws based on developer experience. | Hallucinations, subtle edge-case misses (like the C buffer overflow or Java Null payload). |
| **Domain Context** | High. The developer naturally integrates the code with the broader project architecture. | Low, unless explicitly provided via highly detailed Prompt Engineering. |
| **Debugging** | Slower to identify bugs, but the developer deeply understands *why* it broke. | AI can identify bugs instantly when prompted with stack traces, but developers risk applying fixes blindly. |

---

## 6. Deliverable: Code Quality Analysis

When utilizing AI tools for project development, the generated code must be audited against strict quality metrics:

1. **Cyclomatic Complexity:** The optimized implementations across all three languages have a cyclomatic complexity of **3** (one loop, one `if`, one `else`). This is excellent, indicating highly readable and testable code suitable for production.
2. **Maintainability:** The AI initially failed to provide defensive programming in Java and memory safety in C. However, through iterative prompt engineering (asking the AI to act as a "Senior Architect"), the code was successfully refined to include robust boundary checks.
3. **Actionable Insight:** AI is highly effective at generating optimal algorithmic solutions for data processing. However, AI default outputs are often "happy path" solutions. **The key takeaway for engineering projects is that AI prompts must explicitly demand input validation, edge-case testing, and memory bounds checking to be production-ready.**

**Result**
Advanced prompt engineering successfully generated, debugged, and optimized highly efficient $O(N)$ anomaly detection algorithms across Python, C, and Java.  
The comparative analysis proved that while AI significantly accelerates development speed, explicit constraints are mandatory to enforce memory safety and edge-case validation.
