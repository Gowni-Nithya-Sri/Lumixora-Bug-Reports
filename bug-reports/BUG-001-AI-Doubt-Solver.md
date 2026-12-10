# BUG REPORT – BUG-001

**Bug Title:** AI Doubt Solver Generates Irrelevant Answers and Displays Formatting Errors

**Module:** AI Doubt Solver  
**Feature:** Initial AI Response Generation  
**Severity:** Medium  
**Priority:** Medium  
**Status:** Failed  

### Description
The AI Doubt Solver generates an irrelevant response when a student submits a Computer Science question. The response also contains visible formatting placeholder tokens instead of properly formatted mathematical content.

### Steps to Reproduce
1. Open the Lumixora website.
2. Navigate to AI Doubt Solver.
3. Select Computer Science as the subject.
4. Enter the following question:

   "Explain the difference between Stack and Queue with a simple example."

5. Submit the question.
6. Observe the generated AI response.

### Expected Result
The system should provide a clear and relevant explanation of Stack and Queue, including:
- Stack follows LIFO (Last In, First Out).
- Queue follows FIFO (First In, First Out).
- Simple real-life examples.
- Properly formatted content.

### Actual Result
The system generates a generic and irrelevant response instead of directly explaining Stack and Queue. It also displays formatting errors, including visible placeholder tokens such as `KATEX_DISPLAY_TOKEN_0_XYZ`.

### Impact
Students may receive confusing or incorrect learning material, making it difficult to understand the concepts they are studying.

### Recommendation
Improve the AI response generation process to ensure that answers are relevant to the submitted questions. Fix the mathematical formatting issue so that mathematical expressions are displayed correctly.
