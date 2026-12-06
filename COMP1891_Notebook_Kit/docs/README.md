# COMP1891 (2026–2027) — Notebook Kit

## Included
- `notebooks/01_Section_A_Data_Analysis.ipynb`: real `Property.csv` EDA, cleaning + validation and visualizations.
- `notebooks/02_Section_B_Machine_Learning.ipynb`: B1 regression 3 splits; B2 kNN rating tuning; B3 SVM; B4 K-means/PCA/t-SNE.
- `notebooks/03_Section_C_Facial_Expressions.ipynb`: **new six-class PyTorch CNN training** with FER2013 download, validation/test, saved model, OpenCV face detection, upload tests, six-reference prototype comparison and optional Employees audit.
- `notebooks/06_Section_C_Train_Test_CNN.ipynb`: standalone copy of the complete CNN training/testing exercise.
- `notebooks/07_Section_C_Pretrained_DeepFace_OPTIONAL.ipynb`: previous pretrained-only comparison, **not** a train-from-scratch notebook.
- `notebooks/04_Section_D_AI_Ethics.ipynb`: research scaffold.
- `notebooks/05_Section_E_Conclusion_Reflection.ipynb`: reporting scaffold.
- `notebooks/00_Combined_Coursework.ipynb`: a **single notebook** assembling A–E for coursework submission, as requested by the official brief.
- `data/Property.csv`: unchanged original supplied by the lecturer/user.
- `data/Employees/` and `data/Expressions/`: placeholder directories; **original Employees images were not attached**.
- `data/employee_labels_template.csv`: empty label schema.

## Recommended workflow
1. Download and extract the ZIP. Open the standalone notebooks locally in Jupyter with the root folder as working directory.
2. In Google Colab: upload a notebook (`File > Upload notebook`) then upload `Property.csv` via the notebook's first setup cell. Colab does not automatically copy the companion ZIP dataset into the notebook runtime.
3. For Section C, open `03_Section_C_Facial_Expressions.ipynb`. It downloads FER2013 with `kagglehub` from Kaggle (Internet needed; manual ZIP upload fallback), trains a new 6-class CNN, evaluates held-out images, then optionally uploads photo(s), `Expressions` references and `Employees` folder. See `docs/SECTION_C_TRAINING_HUONG_DAN.md` for exact flags. The ZIP kit contains **no FER2013 images**; these are fetched by the student from the data provider.
4. For classification, check the extreme imbalance: `Rating=1` has one example. The provided KFold + holdout approach is a demonstrator and should be discussed critically.
5. For Section C accuracy or *false neutral* statements, provide independently annotated `data/employee_labels.csv` with `filename,actual_label`. Without verified labels, accuracy must not be claimed.
6. For submission, use **one notebook**, the PDF report and all relevant data in one ZIP. Keep the individual notebooks as working copies only. Remove identities because the brief mandates anonymous marking.
7. Results and charts are generated when cells run and written to `outputs/`. No results are pre-populated or fabricated.

## Local dependencies (Sections A/B)
`python -m pip install -r requirements.txt`

## Section C
Use the notebook installation cell: `kagglehub`, `torch`, `opencv-python-headless`. Internet is needed for the Kaggle image dataset; manual ZIP upload is supported. The six-class CNN is trained locally in Colab or Jupyter, **not loaded from a pretrained checkpoint**. The optional notebook 07 still demonstrates DeepFace pretrained inference. A face-detection failure is recorded as a failure, not silently classified Neutral. Never interpret a face expression as a mental health or productivity measure.

## Verified public documentation
- Google Colab file upload: https://colab.research.google.com/notebooks/io.ipynb
- FER2013 dataset: https://www.kaggle.com/datasets/msambare/fer2013
- Kagglehub: https://github.com/Kaggle/kagglehub
- PyTorch: https://pytorch.org/
- Optional pretrained comparison: https://github.com/serengil/deepface

## Reproducibility and caveat
The notebook kit is an executable learning/starting framework, not a completed individual assessed coursework. The supplied PDF says to upload an anonymous, 3,000-word PDF report, ONE `.ipynb` notebook and all data in a ZIP. C1 / C2 real-world extension / D / E include guidance but require individual research and writing.
