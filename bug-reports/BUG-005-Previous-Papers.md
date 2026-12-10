# BUG REPORT – BUG-005

**Bug Title:** Same Answer Rubric Displayed for Different Questions

**Module:** Lumixora Student Dashboard  
**Feature:** Previous Papers – Question Answer Generation and Evaluation Rubric  
**Severity:** High  
**Priority:** High  
**Status:** Failed

### Description

The Previous Papers section displays multiple questions along with their respective Answer Rubrics.

However, the system appears to provide the same evaluation rubric or answer guidance for different questions, even when the questions require different concepts and explanations.

For example, questions related to AVL Trees, Red-Black Trees, and Heap data structures should have different answer requirements. Instead, the interface displays repeated generic evaluation criteria across multiple questions.

This indicates a possible issue with question-specific answer generation, rubric mapping, or data retrieval.

### Steps to Reproduce

1. Open the Lumixora website.
2. Navigate to the Student Dashboard.
3. Open the Previous Papers section.
4. View the available questions from different units.
5. Click **View Answer Rubric** for multiple questions.
6. Compare the displayed evaluation rubrics.
7. Check whether each question receives its own relevant answer guidance.

### Expected Result

The system should generate or retrieve a unique, question-specific answer rubric for every question.

It should:

- Provide answers relevant to the actual question.
- Generate different evaluation criteria based on the question's topic.
- Include appropriate technical definitions, formulas, examples, and explanations.
- Ensure that rubrics correspond to the correct question and unit.
- Avoid repeating generic evaluation criteria for unrelated questions.

### Actual Result

The interface displays repeated evaluation rubric content for different questions.

For example:

- AVL Tree questions display generic evaluation criteria.
- Red-Black Tree questions display similar generic criteria.
- Heap-related questions also display repeated evaluation guidance.

The displayed rubrics do not sufficiently reflect the specific requirements of their respective questions.

### Impact

Students may receive incorrect or irrelevant guidance while preparing for examinations.

This affects their ability to understand expected answers, identify important concepts, and prepare effectively for university examinations.

### Recommendation

Fix the question-to-answer mapping and question-specific rubric generation functionality.

- Ensure every question has its own corresponding answer rubric.
- Generate evaluation criteria based on the actual question content.
- Verify that question IDs are correctly mapped to their respective answers.
- Avoid reusing generic rubrics across unrelated questions.
- Ensure unit-wise and topic-wise answer relevance.
- Test multiple questions across different units.
- Verify that expanding and collapsing rubrics displays the correct question-specific content.
