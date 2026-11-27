# Network-Analysis-of-the-Mathematics-Curriculum-
Network Analysis of the Mathematics Curriculum for Identifying Bottlenecks and Skill Gaps with the Help of Artificial Intelligence 
# Course–Skill Knowledge Graph for a Mathematics Curriculum

Four Jupyter notebooks (comments are in Persian) that analyze a prerequisite graph, predict course–skill links, and suggest courses for skill gaps.

## Data
Put `Math_curriculum_dataset.xlsx` next to the notebooks, with three sheets:
- `courses`: course_id, name_fa, description_fa, credits, requirement, term
- `prerequisites`: from_id, to_id, type
- `skills`: skill_id, name_fa, description_fa

## Run 
1. `step1_graph.ipynb` → graph metrics and DAG figure (`out/`).
2. `step2_candidates.ipynb` → `out/ratings_sheet.xlsx`. Two raters fill `rater1` / `rater2` (0–3) independently. Save and close the file.
3. `step3_predict.ipynb` → model accuracy (AUC), skill gaps, and `out/review_for_expert.xlsx` for expert review.
4. `step4_recommendations.ipynb` → `out/course_suggestions.xlsx` (course suggestions for skills with gaps).
