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
### 1. Aim
To write and implement programs using AI-assisted programming tools and compare their effectiveness in code generation, debugging, optimization, complexity analysis and unit testing using multiple programming languages.
### 2. AI Tools Required
1. ChatGPT – Code generation, debugging and optimization.
2. Google Gemini – Independent code generation and comparison.
3. Python IDLE / VS Code – Program execution and testing.
### 3. Project Title
EV Battery Monitoring and Fault Detection System
### 4. Problem Statement
Electric vehicles require continuous monitoring of battery parameters such as voltage, current and temperature. Abnormal values can lead to battery performance issues and safety risks.

The objective is to develop a simple program that accepts battery readings, checks them against predefined illustrative limits and identifies abnormal conditions. The same functionality is implemented using Python, C and Java with assistance from multiple AI tools.
### 5. Selected Engineering Scenario
The program monitors three parameters:
- Battery voltage
- Battery current
- Battery temperature
It identifies the following conditions:
- Overvoltage
- Undervoltage
- Overcurrent
- Overheating
- Normal battery condition
Note: The limits used in this educational program are illustrative only. Actual limits must come from the battery manufacturer's specifications.
### 6. Persona-Based Prompting
The following prompt is given to the AI tools to generate the program.

Prompt used in ChatGPT and Google Gemini:
Act as an experienced software developer specializing in
Electric Vehicle Battery Management Systems.

Develop a simple EV battery monitoring and fault detection
program using Python, C and Java.

The program should:
1. Accept battery voltage, current and temperature.
2. Detect overvoltage and undervoltage.
3. Detect overcurrent.
4. Detect overheating.
5. Display whether the battery condition is normal or abnormal.

Use simple programming concepts and provide readable code.
Also explain the working principle, identify possible bugs,
optimize the code, analyse time complexity and generate
suitable unit test cases.


### 7. Python Program
Program:
MIN_VOLTAGE = 42MAX_VOLTAGE = 54MAX_CURRENT = 30MAX_TEMP = 45def monitor_battery(voltage, current, temperature):    faults = []    if voltage < MIN_VOLTAGE:        faults.append("Undervoltage")    if voltage > MAX_VOLTAGE:        faults.append("Overvoltage")    if current > MAX_CURRENT:        faults.append("Overcurrent")    if temperature > MAX_TEMP:        faults.append("Overheating")    if faults:        return faults    return ["Battery condition is NORMAL"]v = float(input("Enter battery voltage: "))i = float(input("Enter battery current: "))t = float(input("Enter battery temperature: "))result = monitor_battery(v, i, t)for fault in result:    print(fault)



Sample Output 1:
Enter battery voltage: 50
Enter battery current: 20
Enter battery temperature: 35

Battery condition is NORMAL


Sample Output 2:
Enter battery voltage: 40
Enter battery current: 35
Enter battery temperature: 50

Undervoltage
Overcurrent
Overheating


### 8. C Program
Program:
#include <stdio.h>

int main()
{
    float voltage, current, temperature;
    int fault = 0;

    printf("Enter battery voltage: ");
    scanf("%f", &voltage);

    printf("Enter battery current: ");
    scanf("%f", &current);

    printf("Enter battery temperature: ");
    scanf("%f", &temperature);

    if (voltage < 42) {
        printf("Undervoltage\n");
        fault = 1;
    }

    if (voltage > 54) {
        printf("Overvoltage\n");
        fault = 1;
    }

    if (current > 30) {
        printf("Overcurrent\n");
        fault = 1;
    }

    if (temperature > 45) {
        printf("Overheating\n");
        fault = 1;
    }

    if (fault == 0) {
        printf("Battery condition is NORMAL\n");
    }

    return 0;
}


Sample Output:
Enter battery voltage: 50
Enter battery current: 35
Enter battery temperature: 30

Overcurrent


### 9. Java Program
Program:
import java.util.Scanner;

public class EVBatteryMonitor {

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        System.out.print("Enter battery voltage: ");
        double voltage = sc.nextDouble();

        System.out.print("Enter battery current: ");
        double current = sc.nextDouble();

        System.out.print("Enter battery temperature: ");
        double temperature = sc.nextDouble();

        boolean fault = false;

        if (voltage < 42) {
            System.out.println("Undervoltage");
            fault = true;
        }

        if (voltage > 54) {
            System.out.println("Overvoltage");
            fault = true;
        }

        if (current > 30) {
            System.out.println("Overcurrent");
            fault = true;
        }

        if (temperature > 45) {
            System.out.println("Overheating");
            fault = true;
        }

        if (!fault) {
            System.out.println("Battery condition is NORMAL");
        }

        sc.close();
    }
}


Sample Output:
Enter battery voltage: 50
Enter battery current: 20
Enter battery temperature: 35

Battery condition is NORMAL


### 10. Code Debugging and Bug Identification
During code analysis, the following potential errors were identified.
Bug	Description	Solution
Bug 1	Using if-elif may display only the first detected fault.	Use independent if conditions.
Bug 2	Incorrect threshold values may produce wrong results.	Verify limits with battery specifications.
Bug 3	Missing input validation may allow negative or invalid readings.	Validate input before processing.
Bug 4	Incorrect variable names may cause errors.	Use consistent variable names.

Example of an incorrect condition:
if voltage < 42:    print("Undervoltage")elif current > 30:    print("Overcurrent")elif temperature > 45:    print("Overheating")



Corrected approach:
if voltage < 42:    print("Undervoltage")if current > 30:    print("Overcurrent")if temperature > 45:    print("Overheating")



The corrected approach allows multiple faults to be detected simultaneously.
### 11. Code Optimization
The programs are optimized by:
1. Using separate conditions to identify multiple faults.
2. Avoiding unnecessary repeated calculations.
3. Using meaningful variable names.
4. Maintaining simple and readable program structures.
5. Using reusable functions wherever appropriate.
### 12. Time Complexity Analysis
Programming Language	Time Complexity	Space Complexity
Python	O(1)	O(1)
C	O(1)	O(1)
Java	O(1)	O(1)

Explanation: The program performs a fixed number of comparisons irrespective of the input size. Therefore, its time complexity is O(1).

For the Python implementation, the fault list has a maximum of four entries, so its auxiliary space is also O(1).
### 13. Unit Testing
The following test cases are used to verify the program.
Test Case	Voltage (V)	Current (A)	Temperature (°C)	Expected Result
1	50	20	35	Normal
2	40	20	35	Undervoltage
3	56	20	35	Overvoltage
4	50	35	35	Overcurrent
5	50	20	50	Overheating
6	40	35	50	Multiple faults

### 14. Comparison of Multiple AI Tools
The same programming task is provided to ChatGPT and Google Gemini.
Evaluation Criteria	ChatGPT	Google Gemini
Code generation	To be evaluated	To be evaluated
Code readability	To be evaluated	To be evaluated
Bug identification	To be evaluated	To be evaluated
Code optimization	To be evaluated	To be evaluated
Complexity analysis	To be evaluated	To be evaluated
Unit test generation	To be evaluated	To be evaluated

Observation: Both AI tools can assist in generating code and identifying programming errors. Their actual performance should be compared by executing their generated programs and checking the outputs against the expected results.
### 15. Manual Coding vs AI-Assisted Coding
Criteria	Manual Coding	AI-Assisted Coding
Code generation	Written manually	Generated using AI prompts
Development time	Generally higher	Generally lower
Debugging	Programmer identifies errors	AI suggests possible corrections
Code optimization	Requires manual analysis	AI suggests improvements
Learning	Improves independent coding skills	Helps understand programming concepts
Accuracy	Depends on programmer	Requires verification
Testing	Test cases written manually	AI can generate test cases

### 16. Actionable Insights
Based on the experiment, the following insights are obtained:
1. AI tools help generate programs in multiple programming languages.
2. Persona-based prompting improves the relevance of generated code.
3. AI-assisted debugging helps identify logical and syntax errors.
4. Code optimization improves readability and maintainability.
5. Complexity analysis helps understand program efficiency.
6. Unit testing helps verify the correctness of generated programs.
7. AI-generated code must always be tested before real-world implementation.
### 17. Result
The EV battery monitoring and fault detection program was developed using Python, C and Java with assistance from AI programming tools. The generated programs were analysed for code quality, debugging, optimization, time complexity and unit testing.
### 18. Conclusion
Thus, AI-assisted programming and debugging were studied by developing an EV battery monitoring application using multiple programming languages. The experiment demonstrated that AI tools can reduce development time, assist in identifying errors, improve code readability and generate test cases. However, manual verification and testing are essential to ensure the correctness and reliability of AI-generated programs.
# Result: The corresponding Prompt is executed successfully.
