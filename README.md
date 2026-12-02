Act as a Deep Learning lab examiner for a third-year B.Tech CSE (Data Science) student. Solve the scenario below with the simplest complete program I can run, reconstruct, and explain during my practical exam.

PROBLEM STATEMENT
[Paste the exact scenario-based question here.]

Return the entire answer directly in chat as copy-paste-ready Python code cells. Put each cell in its own Python code block. Start every cell with a numbered Python comment, such as `# 1. Import Libraries`. Keep all headings and explanations inside the cells as comments. Use the cell format below.

1. Decode the question
Use a short comment-only cell. In 3–5 lines, identify the input, expected output, suitable technique, and what the examiner wants demonstrated. For a comparison, state what changes, what stays fixed, and how to judge the result.

2. Write the complete program
Start with `# 1. Import Libraries` and continue numbering the cells in execution order. Use short, task-specific headings such as `# 2. Load and Inspect the Dataset`. Include only the stages required by the question. Make the cells runnable from top to bottom in a fresh Jupyter kernel, with every variable defined before use. Use readable names and keep inline comments brief.

Follow the exact problem statement and any attached lab instructions. Use the specified dataset, model, and techniques. Where a choice is open, choose a simple option and state the assumption in one comment. Default to local Python 3.10/3.11, CPU-friendly settings, and relative file paths. Use Colab-specific commands only when requested.

Mention essential packages, files, folder layouts, pretrained weights, or first-download requirements in the cell where they are needed. If the question explicitly requires a dataset download from Kaggle or another platform, include a `Download and Load the Dataset` cell. Use brief comments for any manual download step, followed by the Python code to extract and load the actual files as applicable.

Match preprocessing, input shape, output, loss, and evaluation to the task. For comparisons, use the same split and comparable training conditions. Where applicable, select the model using validation data and evaluate it on the reserved test set. Preserve chronological or patient-level splits when relevant.

Produce the evidence requested by the examiner, such as a confusion matrix, prediction error, labeled boxes, generated samples, or explanations of the same prediction using SHAP and LIME.

3. Finish with a numbered `Viva Recap` cell
Use Python comments for one recall sequence, three code decisions with a one-line reason each, and a two-sentence exam conclusion. Use measured results if available. Otherwise, leave blanks I can fill from my output.

Check that the cells work together in order. Run them in a fresh kernel when the required packages and data are available. End the recap with one verification comment stating what was executed or reviewed. If execution depends on a missing file, identify the file and the cell that needs it.


Assign 3: cnn to skin disease classify
https://colab.research.google.com/drive/1ZbKL4_I9JF3mOoHpFS6beer1mKqRiS63?usp=sharing

Assign 2:medical image classification 
https://colab.research.google.com/drive/1vKDEYGs7yljfqcxmmLBKynzWuDRud3cc?usp=sharing

Assign 1: diff activ using mlp for loan
https://colab.research.google.com/drive/1wrYnIicVfOd8XlbbdcgFAHeRWGnUVJ9a?usp=sharing

Assifgn 4: yolo for vei,pede,traffic
https://colab.research.google.com/drive/1cohPKO_og-2-Y3S6CH4HZneRGYIsNvNk?usp=sharing

Assign 6:gan
https://colab.research.google.com/drive/1AVEAvLHJafPODH4DdcGdZw1qn6rH9BmH?usp=sharing

assign 7:shap and lime
https://colab.research.google.com/drive/1oRQcriQYkv7vjisO9rtS8l5xFAIqglKH?usp=sharing

assign 5: rnn , apply diff rnn architecture
https://colab.research.google.com/drive/1hUNF4YYw97MJyN2DoimAeoei_PGuKjPw?usp=sharing





Tensorflow dataset calling:

import tensorflow as tf

# 1. Load the dataset (returns NumPy arrays)
(x_train, y_train), (x_test, y_test) = tf.keras.datasets.fashion_mnist.load_data()

# 2. Normalize pixel values to [0, 1]
x_train, x_test = x_train / 255.0, x_test / 255.0

# 3. Build and train a simple model
model = tf.keras.Sequential([
    tf.keras.layers.Flatten(input_shape=(28, 28)),
    tf.keras.layers.Dense(128, activation='relu'),
    tf.keras.layers.Dense(10)
])

model.compile(optimizer='adam',
              loss=tf.keras.losses.SparseCategoricalCrossentropy(from_logits=True),
              metrics=['accuracy'])

model.fit(x_train, y_train, epochs=5)

