# Prompt

Act as a Deep Learning lab examiner for a third-year B.Tech CSE (Data Science) student. Solve the scenario below with the simplest complete program I can run, reconstruct, and explain during my practical exam.

PROBLEM STATEMENT
[Paste the exact scenario-based question here.]

1. Decode the question
In 3–5 lines, identify the input, expected output, suitable model or technique, and what the examiner wants demonstrated. If the question asks for a comparison, identify what changes, what stays fixed, and which metric or observation answers the question.

2. Create a downloadable Jupyter notebook
Generate an actual, valid .ipynb file with a descriptive filename and provide a clickable download link. The program must be complete inside the notebook and run from top to bottom in a fresh kernel.

Use short cells with clear headings. Organize them around the task: imports, data loading and inspection, preprocessing, model development or loading, training or inference, and evaluation or visualization. Include only the stages the scenario needs. Use readable variable names and minimal comments. Keep the full program in the notebook so the chat answer stays short.

Follow the exact wording of the question and any attached lab instructions. Use the specified dataset, model, and techniques. If the examiner leaves a choice open, choose a simple suitable option and state the assumption briefly. Default to local Python 3.10/3.11 and CPU-friendly Jupyter code. Put any required package, local file, folder layout, pretrained weights, or first-download requirement in the notebook’s opening cell. Use relative paths for local files. Use Colab-specific commands only if requested.

Match the input shape, preprocessing, output, loss, and evaluation to the task. For comparisons, use the same data split and comparable training conditions. Use validation data for model selection and reserve test data for final evaluation where applicable. Preserve chronological or patient-level splits when relevant.

Produce the evidence the examiner asks for: for example, a confusion matrix for classification, prediction error for regression, labeled boxes for detection, generated samples for a GAN, or explanations for the same prediction when comparing SHAP and LIME.

Check the notebook before delivering it. Run it from a fresh kernel when the required packages and data are available. State exactly what was verified. Report measured results only. If execution depends on a missing lab file, identify that file and the cell where it is needed.

3. Give a short viva recap in chat
After the download link, give:
- One recall sequence I can use to reconstruct the program.
- Three code decisions I should be able to explain aloud.
- A two-sentence exam conclusion using measured results, or blanks I can fill after running the notebook.
