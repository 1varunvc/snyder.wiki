# Bug Severity and Priority Levels (S1-S6; P1-P6)

This document outlines the standard levels for categorizing bug **Severity (S)** and **Priority (P)** from S1 to S6, where **S1** represents the highest level of severity or priority.

## Bug Severity Levels

Severity levels indicate the **impact** of a bug on the system or user experience. They help determine how serious the defect is and what parts of the application are affected.

### **S1 - Critical Severity**
- **Impact**: The bug causes complete failure or system crash, leading to major data loss or a total shutdown of the application. Critical features are completely unusable.
- **Example**: The application fails to start, or a major feature crashes the system.

### **S2 - High Severity**
- **Impact**: A major feature is non-functional or behaves incorrectly, resulting in a serious issue that affects a large portion of the application, though the system remains partially operable.
- **Example**: A core feature, such as user authentication, fails but other features are still usable.

### **S3 - Moderate/Medium Severity**
- **Impact**: The bug affects a secondary feature, causes degraded performance, or produces a noticeable error that users can work around without losing significant functionality.
- **Example**: A search function returns incorrect results but the application remains otherwise fully functional.

### **S4 - Low Severity**
- **Impact**: The bug affects a non-essential feature, presents minor inconvenience, or involves visual inconsistencies. No major functionality is blocked.
- **Example**: A misaligned button or minor UI issue that does not prevent feature use.

### **S5 - Trivial Severity**
- **Impact**: Purely cosmetic issues that do not affect user experience or functionality in any significant way.
- **Example**: Spelling errors in tooltips, color mismatches, or minor visual misalignments.

### **S6 - Enhancement** (Optional)
- **Impact**: A suggested improvement or feature request that would enhance usability but is not critical to current functionality.
- **Example**: Adding an animation to enhance user experience.

## Bug Priority Levels

Priority levels indicate the **urgency** of fixing a bug and help define the order in which bugs need to be addressed.

### **P1 - Immediate Priority**
- **Urgency**: The bug needs to be resolved immediately due to its significant impact on functionality or service availability. Fixes are required in the next patch/hotfix.
- **Example**: System crash or severe data loss affecting all users.

### **P2 - High Priority**
- **Urgency**: The issue must be addressed promptly but is not as time-sensitive as P1. Should be fixed in the next scheduled release.
- **Example**: A critical feature fails, but a workaround exists that mitigates its impact temporarily.

### **P3 - Medium Priority**
- **Urgency**: Requires attention and should be fixed, but can be postponed to future releases or regular patches. Usually does not block major workflows.
- **Example**: A UI component that functions incorrectly but has a reasonable workaround available.

### **P4 - Low Priority**
- **Urgency**: The issue is acknowledged but has minimal impact on functionality or user experience. It can be addressed when convenient.
- **Example**: Minor visual inconsistencies or non-standard behaviors that do not affect usability.

### **P5 - Very Low Priority**
- **Urgency**: Cosmetic or trivial issues that have little to no impact on usability. Typically bundled with enhancement work.
- **Example**: Text alignment issues in a non-critical section of the interface.

### **P6 - Enhancement Priority** (Optional)
- **Urgency**: This involves new features or suggested improvements that do not affect current functionality but are marked for future implementation.
- **Example**: Adding tooltips or minor features to improve user experience.

## Summary Table

| **Level** | **Severity (S)**                   | **Priority (P)**                   |
|-----------|-----------------------------------|-----------------------------------|
| S1/P1     | Critical Failure/System Crash      | Immediate fix required            |
| S2/P2     | Major Feature Breakdown            | High urgency, next release        |
| S3/P3     | Secondary Feature Impacted         | Medium urgency, future release    |
| S4/P4     | Minor/Low Functional Impact        | Low urgency, whenever feasible    |
| S5/P5     | Cosmetic/Trivial Issues            | Very low urgency                  |
| S6/P6     | Enhancements/Suggested Features    | Enhancement for future updates    |

## Usage Notes

- **Severity** describes **how bad** the bug is, while **Priority** describes **how soon** it should be fixed.
- Depending on the team's workflow, Severity and Priority may change as more information becomes available or as issues are mitigated by workarounds.