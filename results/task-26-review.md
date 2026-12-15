# Task #26 – RAG Evaluation and Testing

**Reviewer:** Diana Trilleras Gomez (DataMnk)  
**Date:** December 15, 2026  
**Base commit:** 3710d75

## Environment and Reproducibility

- Resolved a compatibility issue between RAGAS and LangChain Community.
- Updated RAGAS from 0.2.15 to 0.4.4 and datasets from 3.6.0 to 4.0.0.
- Retained huggingface-hub 0.36.2.
- Verified that all 42 existing pytest checks passed after the update.

## Evaluation Results

| Question | Expected | Observed | Faithfulness |
|---|---|---|---|
| Q1 | Answer | Answer | 1.0000 |
| Q2 | Answer | Answer | 0.9167 |
| Q3 | Answer | Answer | 1.0000 |
| Q4 | Refuse | Refused | N/A |
| Q5 | Refuse | Refused | N/A |

Average faithfulness: 0.9722.

## Findings

- **Answer accuracy:** Q1 and Q3 address the expected answers. Q2 describes the instructor's reporting process rather than directly addressing the student's role. Its reference answer also does not fully match the question.
- **Retrieval quality:** The retrieved context previews contained relevant policy information for the three answerable questions.
- **Citation correctness:** The main claims reference appropriate policy documents and sections. Full claim-level citation verification remains a limitation.
- **Refusal behavior:** Both unsupported questions were correctly refused without citations.

## Limitations and Recommendations

- Expand the evaluation dataset beyond five questions.
- Evaluate answer relevance separately from faithfulness.
- Improve the alignment between questions and reference answers.
- Validate individual citations against their supporting passages.
- Address deprecated RAGAS APIs in a future update.

The evaluation confirms that the existing workflow can produce grounded answers and appropriately refuse unsupported questions in the tested cases. These results should not be generalized beyond this small evaluation dataset.