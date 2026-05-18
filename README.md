# Assignment II - SDD, BDD, and TDD in AI-Assisted Software Development

## Student Information

- Name: Tseng Paul
- Student ID:
- Course: CS351
- Date: 2026/05/18
- Due Date: 2026/05/31

---

# 1. Introduction

AI-assisted software development means using AI tools to help developers generate code, design test cases, explain requirements, or improve software documents. AI can produce software artifacts quickly, but it may misunderstand unclear instructions. Therefore, developers still need to describe the system requirements carefully.

Clear requirements are important because AI tools depend heavily on prompts and specifications. If the developer only gives a vague description, the AI may generate code that looks correct but does not actually follow the expected business rules. In this assignment, the Student Grade Calculator has specific score weights, grade intervals, rounding rules, and input limitations. These details must be clearly defined before implementation.

SDD, BDD, and TDD are useful in the AI era because they guide different parts of development. SDD explains what the system should do. BDD describes how the system should behave from a user’s perspective. TDD defines test cases before implementation so developers can check whether the AI-generated solution is correct.

---

# 2. Definition of SDD

Specification-Driven Development, or SDD, is a development approach that starts from a clear written specification. The purpose of SDD is to define the system goal, functional requirements, input, output, constraints, and acceptance criteria before coding.

In SDD, developers focus on describing what the software must accomplish. A good specification reduces misunderstanding and provides a reference for both humans and AI tools. When using AI-assisted development, SDD can help the AI understand the exact rules that must be followed.

---

# 3. SDD: Student Grade Calculator

## 3.1 Goal

The goal of the Student Grade Calculator is to calculate a student’s final weighted score and assign the correct letter grade based on assignment, midterm exam, final exam, and project scores.

## 3.2 Functional Requirements

1. The system shall receive four numeric scores: Assignment, Midterm Exam, Final Exam, and Project.
2. The system shall calculate the final score using the required weight of each component.
3. The system shall round the final score to one decimal place before displaying it.
4. The system shall assign a letter grade according to the final rounded score.
5. The system shall reject any score that is less than 0 or greater than 100.
6. The system shall not calculate the final grade if any input value is invalid.

## 3.3 Input

The system requires the following input values:

- Assignment score: numeric value from 0 to 100
- Midterm Exam score: numeric value from 0 to 100
- Final Exam score: numeric value from 0 to 100
- Project score: numeric value from 0 to 100

## 3.4 Output

The system produces the following output:

- Final weighted score rounded to one decimal place
- Letter grade: A, B, C, D, or F
- Error message when an invalid score is entered

## 3.5 Grade Rules

The final score is calculated as:

Final Score = Assignment × 0.30 + Midterm × 0.20 + Final Exam × 0.30 + Project × 0.20

Letter grade rules:

| Final Score Range | Letter Grade |
|---|---|
| 90.0 to 100.0 | A |
| 80.0 to less than 90.0 | B |
| 70.0 to less than 80.0 | C |
| 60.0 to less than 70.0 | D |
| Below 60.0 | F |

## 3.6 Acceptance Criteria

1. If the input scores are 88, 76, 91, and 84, the system shall calculate the final score as 85.7 and assign grade B.
2. If the final score is exactly 90.0, the system shall assign grade A.
3. If any input score is 101, the system shall display an invalid input message and stop the calculation.
4. If any input score is negative, the system shall not produce a final score or letter grade.
5. The displayed final score must always contain one digit after the decimal point.

---

# 4. Definition of BDD

Behavior-Driven Development, or BDD, describes software requirements through concrete behavior examples. It usually uses the Given-When-Then format.

BDD helps developers, users, and AI tools understand how the system should behave in real situations. Instead of only describing abstract requirements, BDD provides scenarios that show the input condition, the action, and the expected result.

---

# 5. BDD: Student Grade Calculator

## Scenario 1: Student receives grade B

Given the assignment score is 88  
And the midterm exam score is 76  
And the final exam score is 91  
And the project score is 84  
When the system calculates the final grade  
Then the final score should be 85.7  
And the letter grade should be B  

## Scenario 2: Student receives grade D

Given the assignment score is 65  
And the midterm exam score is 58  
And the final exam score is 70  
And the project score is 62  
When the system calculates the final grade  
Then the final score should be 64.5  
And the letter grade should be D  

## Scenario 3: Student reaches the boundary for grade A

Given the assignment score is 90  
And the midterm exam score is 90  
And the final exam score is 90  
And the project score is 90  
When the system calculates the final grade  
Then the final score should be 90.0  
And the letter grade should be A  

## Scenario 4: Student enters an invalid score

Given the assignment score is 85  
And the midterm exam score is 102  
And the final exam score is 78  
And the project score is 90  
When the system checks the input values  
Then the system should display an invalid input message  
And the system should not calculate the final score  

---

# 6. Definition of TDD

Test-Driven Development, or TDD, is a development approach where developers write test cases before writing the actual implementation. The purpose is to define expected results first and then create software that passes those tests.

The TDD cycle has three steps:

| Step | Meaning |
|---|---|
| Red | Write a failing test before implementation |
| Green | Write the simplest solution to pass the test |
| Refactor | Improve the solution while keeping tests passed |

In this assignment, no code is required. The focus is to design test cases that can verify the Student Grade Calculator.

---

# 7. TDD: Student Grade Calculator

## Scenario 1: Normal Test Cases

### Test Case 1: Calculate grade B

#### Input

- Assignment: 88
- Midterm: 76
- Final Exam: 91
- Project: 84

#### Expected Calculation

Final Score = 88 × 0.30 + 76 × 0.20 + 91 × 0.30 + 84 × 0.20  
Final Score = 26.4 + 15.2 + 27.3 + 16.8  
Final Score = 85.7

#### Expected Output

- Final Score: 85.7
- Letter Grade: B

### Test Case 2: Calculate grade C

#### Input

- Assignment: 72
- Midterm: 68
- Final Exam: 75
- Project: 80

#### Expected Calculation

Final Score = 72 × 0.30 + 68 × 0.20 + 75 × 0.30 + 80 × 0.20  
Final Score = 21.6 + 13.6 + 22.5 + 16.0  
Final Score = 73.7

#### Expected Output

- Final Score: 73.7
- Letter Grade: C

---

## Scenario 2: Boundary Test Cases

### Test Case 1: Exact boundary for grade A

#### Input

- Assignment: 90
- Midterm: 90
- Final Exam: 90
- Project: 90

#### Expected Calculation

Final Score = 90 × 0.30 + 90 × 0.20 + 90 × 0.30 + 90 × 0.20  
Final Score = 27.0 + 18.0 + 27.0 + 18.0  
Final Score = 90.0

#### Expected Output

- Final Score: 90.0
- Letter Grade: A

### Test Case 2: Exact boundary for grade D

#### Input

- Assignment: 60
- Midterm: 60
- Final Exam: 60
- Project: 60

#### Expected Calculation

Final Score = 60 × 0.30 + 60 × 0.20 + 60 × 0.30 + 60 × 0.20  
Final Score = 18.0 + 12.0 + 18.0 + 12.0  
Final Score = 60.0

#### Expected Output

- Final Score: 60.0
- Letter Grade: D

---

## Scenario 3: Invalid Input Test Cases

### Test Case 1: Score greater than 100

#### Input

- Assignment: 85
- Midterm: 102
- Final Exam: 78
- Project: 90

#### Expected Calculation

The midterm score is greater than 100, so the system should reject the input.

#### Expected Output

- Final Score: Not calculated
- Letter Grade: Not assigned
- Error Message: Invalid input. Scores must be between 0 and 100.

### Test Case 2: Negative score

#### Input

- Assignment: 70
- Midterm: 65
- Final Exam: -5
- Project: 80

#### Expected Calculation

The final exam score is less than 0, so the system should reject the input.

#### Expected Output

- Final Score: Not calculated
- Letter Grade: Not assigned
- Error Message: Invalid input. Scores must be between 0 and 100.

---

# 8. Comparison of SDD, BDD, and TDD

| Item | SDD | BDD | TDD |
|---|---|---|---|
| Full Name | Specification-Driven Development | Behavior-Driven Development | Test-Driven Development |
| Main Focus | System requirements and rules | User behavior and expected scenarios | Test cases and correctness |
| Main Question | What should the system do? | How should the system behave? | How can we verify the result? |
| Typical Format | Requirement list, input, output, constraints, acceptance criteria | Given-When-Then scenarios | Test cases with input and expected output |
| Best Used For | Defining the whole system clearly | Communicating behavior with examples | Checking whether implementation is correct |
| AI-era Value | Helps AI understand complete requirements | Helps AI generate behavior that matches user expectations | Helps verify AI-generated code objectively |
| Example in This Assignment | Define grade weights and grade rules | Describe what happens when a student gets grade B | Test whether a final score of 90.0 returns grade A |

---

# 9. Reflection

Among SDD, BDD, and TDD, I think BDD is the easiest approach for me to understand because it describes software behavior through concrete examples. The Given-When-Then format is simple and close to how users think. For example, when a student enters four scores, the system calculates the final score and returns a letter grade. This structure makes the expected behavior clear.

When working with AI coding tools, I think TDD is the most useful approach. AI can generate code quickly, but the generated code may contain hidden mistakes. If developers prepare test cases first, they can use those tests to check whether the AI-generated program follows the correct rules. For the Student Grade Calculator, TDD can verify normal cases, boundary cases, and invalid input cases.

SDD is also important because it reduces unclear AI prompts. Instead of simply asking AI to “make a grade calculator,” SDD provides detailed information such as score weights, input range, output format, rounding rule, and grade intervals. This helps the AI produce a more accurate result.

BDD helps describe user expectations by turning requirements into readable scenarios. These scenarios are useful because both developers and non-technical users can understand them. For example, a boundary case like exactly 90.0 should clearly return grade A.

TDD helps check whether AI-generated code is correct because each test case has a clear input and expected output. If the program fails a test, developers can immediately know which rule is not implemented correctly.

In future software projects, I would combine these three approaches. First, I would use SDD to define the complete system requirements. Second, I would use BDD to describe important user scenarios. Finally, I would use TDD to create test cases before implementation. This process can help me guide AI tools more effectively and evaluate whether the generated results are reliable.

---

# 10. References / AI Tool Usage

- Assignment II GitHub Repository: YZUCSE_CS351 AssignmentII
- ChatGPT was used to help organize the report structure, create original SDD/BDD/TDD examples, and check score calculations.