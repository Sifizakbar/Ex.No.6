# Ex.No.6 AI-Assisted Programming and Debugging

# Date: 10-12-2026
# Register no: 212225040414
# Aim: Write and implement Python code that integrates with multiple AI tools to automate the task of interacting with APIs, comparing outputs, and generating actionable insights with Multiple AI Tools

#AI Tools Required:

# Explanation:
Experiment the persona pattern as a programmer for any specific applications related with your interesting area. 
Generate the outoput using more than one AI tool and based on the code generation analyse and discussing that. 
Learnerss generate

Python
C
Java
using AI.

Then

identify bugs
optimise code
explain complexity
generate unit tests
Finally compare manual coding versus AI-assisted coding. 
Deliverable

Code quality analysis.

# Output:

### 1. Code Generation Across Languages

#### Python (Sensor Reading & Alert Helper)
Prompt used:
> Write a short Python function that reads a list of daily soil moisture percentages and returns the days that fall below a safe limit.

```python
def find_dry_days(readings, min_moisture=30.0):
    if not readings:
        return []
    return [day + 1 for day, val in enumerate(readings) if val < min_moisture]


print(find_dry_days([42.0, 28.5, 31.0, 24.0]))
C (Moving Average Filter for Embedded Sensors)Prompt used:Write a clean C function to calculate the average of an integer sensor array safely without integer overflow issues.C#include <stdio.h>

double compute_average(const int *values, int count) {
    if (values == NULL || count <= 0) {
        return 0.0;
    }
    long long sum = 0;
    for (int i = 0; i < count; i++) {
        sum += values[i];
    }
    return (double)sum / count;
}

int main(void) {
    int sample[] = {410, 425, 398, 440};
    printf("Average: %.2f\n", compute_average(sample, 4));
    return 0;
}
```
Java (API Response Status Parser)

Prompt used:Write a small Java helper method that checks an HTTP status code and returns a clear message for API calls in a backend service.
```
Javapublic class ApiStatusHelper {
    public static String describeStatus(int statusCode) {
        if (statusCode >= 200 && statusCode < 300) {
            return "OK: Request succeeded";
        } else if (statusCode == 401 || statusCode == 403) {
            return "Auth Error: Check API key or token";
        } else if (statusCode == 404) {
            return "Not Found: Check endpoint URL";
        } else if (statusCode >= 500) {
            return "Server Error: Retry after a short delay";
        }
        return "Other Status: " + statusCode;
    }

    public static void main(String[] args) {
        System.out.println(describeStatus(200));
        System.out.println(describeStatus(503));
    }
}
```
2. Bug Identification and OptimizationDuring testing, AI-generated drafts sometimes had small issues that needed fixing:
   Bug Found (C Array Size / Empty Input): Early drafts did not check count <= 0 or NULL pointers, which can cause division by zero or invalid memory access.
   Adding a guard check made the function safe.Bug Found (API Error Handling):
   Basic API snippets often assumed every response is 200 OK and crashed or misread JSON when a request timed out or returned a 4xx/5xx error.
   Adding status checks and timeout handling made it much more reliable.Optimization: Instead of looping multiple times over lists or rebuilding strings inside loops, we kept single-pass checks and clean helper functions so the code stays readable and fast.
3. Time and Space Complexityfind_dry_days (Python): Time complexity is O(n) because it scans each reading once; space complexity is O(k) where k is the number of dry days returned.compute_average (C): Time complexity is O(n) over count elements; space complexity is O(1) since only a running sum variable is stored.describeStatus (Java): Time complexity is O(1) and space complexity is O(1) because it checks fixed numeric ranges without extra data structures.
4. Unit TestsPython Unit Test (unittest)Pythonimport unittest

```
def find_dry_days(readings, min_moisture=30.0):
    if not readings:
        return []
    return [day + 1 for day, val in enumerate(readings) if val < min_moisture]


class TestDryDays(unittest.TestCase):
    def test_mixed_readings(self):
        self.assertEqual(find_dry_days([40, 25, 35, 18], 30), [2, 4])

    def test_empty_input(self):
        self.assertEqual(find_dry_days([], 30), [])


if __name__ == "__main__":
    unittest.main()
Java Unit Test (Plain Assertion Check)Javapublic class ApiStatusHelperTest {
    public static void main(String[] args) {
        assert ApiStatusHelper.describeStatus(200).startsWith("OK");
        assert ApiStatusHelper.describeStatus(404).startsWith("Not Found");
        assert ApiStatusHelper.describeStatus(500).startsWith("Server Error");
        System.out.println("All status tests passed.");
    }
}
```
5. Manual Coding vs. AI-Assisted CodingAspectManual CodingAI-Assisted CodingSpeed to First DraftSlower when starting boilerplate or new APIs from scratchFast at generating starter code and test templatesUnderstanding LogicHigh from the start because you write every line yourselfNeeds careful reading and tracing so you do not miss subtle bugsEdge Cases & ErrorsOften caught while thinking through inputsAI can miss edge cases; still needs human review and testingBest Use in ProjectsCore architecture, hardware/domain rules, and final debuggingBoilerplate, syntax reminders, test drafts, and refactoring ideas
# Conclusion:
AI-assisted coding saves time on routine setup, test cases, and quick explanations in Python, C, and Java, while manual review and testing remain essential to catch bugs, verify edge cases, and keep project code clean and dependable.

# Result: The corresponding Prompt is executed successfully.
