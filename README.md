# LLM-Assisted Inductive Categorization of Prebid Requests for Information

This repository has the code and data for the paper:

> Mansouri, A., S. Babaee, and A. Erfani. "Large Language Models for Inductive Categorization of Construction Text: A Validated Multimodel Workflow Applied to Prebid Requests for Information." *Journal of Management in Engineering* (under review).

The workflow uses several large language models (LLMs) to build a codebook from the data (inductive categorization), keeps only the categories that recur across models and runs, asks researchers to review and freeze the codebook, and then applies the frozen codebook to held-out records with a three-model ensemble. The labels are checked against human annotators. The prompts are generic: the study-specific context is entered only through a short data description and a categorization guidance, so the workflow can be applied to other text corpora.

In the study, the workflow was run twice on the same corpus: once for the **information need** in bidders' questions, and once for the **response action** in agencies' answers.

## Repository contents

| File | Description |
|---|---|
| `inductive_categorisation_pipeline.ipynb` | The full workflow (Steps 1–7), one dimension per run |
| `qa_dataset.xlsx` | Raw input: 51,467 prebid question-and-answer records |
| `Human_Subset.xlsx` | Raw input for Step 7: human labels for the 1,025-record annotation subset |
| `requirements.txt` | Python packages |
| `.env.example` | Template for the API keys |
| `supplemental/` | Supplemental Materials of the paper (Tables S1–S5, Figs. S1–S3) |

All inputs are read from, and all outputs are written to, the folder that holds the notebook. Outputs go to `runs/question/` and `runs/answer/`.

## Data

### `qa_dataset.xlsx`

Prebid question-and-answer records published by eight state departments of transportation (DOTs) for lettings from 2020 to mid-2026. Each row is one bidder question and the agency's answer.

| Column | Content |
|---|---|
| `ID` | Unique record ID, used as the item ID throughout the workflow |
| `State` | Arizona, Georgia, Iowa, Kansas, Nebraska, New Jersey, West Virginia, or Wisconsin |
| `Year`, `Letting` | Letting year and letting date |
| `Proposal`, `Call Order` | Project identifiers used by the agency |
| `Subject` | Subject line of the question, where the agency provides one |
| `Question` | Bidder's question (text categorized in the question run) |
| `Answer` | Agency's answer (text categorized in the answer run) |
| `Asked`, `Answered` | Time stamps, where the agency provides them |

Records per state: Iowa 8,412; West Virginia 7,469; Georgia 7,313; Wisconsin 6,843; New Jersey 6,634; Arizona 6,333; Kansas 4,732; Nebraska 3,731. 234 records have no question text and 665 have no answer text; the workflow drops empty texts. The text is reproduced as published by the agencies, including any contact details that appear in it.

### `Human_Subset.xlsx`

The 1,025 records of the annotation subset (10% of the test partition), with the same record columns plus one label column per annotator and dimension:

```
category_name_Question_Annotator1 ... category_name_Question_Annotator3
category_name_Answer_Annotator1   ... category_name_Answer_Annotator3
```

Labels are category names from the frozen codebooks. Annotator numbers are assigned within each dimension. Step 7 reads only the columns for the current dimension and matches rows to items by `ID`. The split in Step 1 (seed 42) selects exactly these 1,025 records.

## Requirements

- Python 3.10 or later and Jupyter (or Google Colab).
- API keys for Anthropic and OpenAI (discovery and assignment).
- [Ollama](https://ollama.com) for the open-weight models (consolidation and assignment), with a GPU. Gemma 4 31B needs about 24 GB of GPU memory at 4-bit; Gemma 4 12B fits on 16 GB. The study used Google Colab with an NVIDIA L4 GPU.

| Role | Model | Key in `MODELS` |
|---|---|---|
| Discovery | Claude Sonnet 5.5, GPT-6.1 Sol | `claude`, `gpt` |
| Consolidation | Gemma 4 31B (Ollama) | `gemma31` |
| Assignment ensemble | GPT-6.1 Sol, Claude Sonnet 5.5, Gemma 4 12B (Ollama) | `gpt`, `claude`, `gemma12` |
| Embeddings | all-mpnet-base-v2 (Sentence-Transformers) | `EMBEDDING_MODEL` |

## Setup

```bash
git clone <repository-url>
cd <repository-folder>
pip install -r requirements.txt
cp .env.example .env          # then paste your API keys into .env
ollama pull gemma4:31b
ollama pull gemma4:12b
```

API keys are looked up in this order: Colab Secrets, the `.env` file next to the notebook, environment variables, and finally a prompt. `.env` is listed in `.gitignore`; never commit it.

Check the Ollama library for the exact model tags before pulling. The notebook's Ollama cell can also install and start Ollama on Linux or Colab; on Windows or macOS, start the Ollama app yourself and set `START_OLLAMA = False`.

**Google Colab.** Open the notebook in Colab, choose a GPU runtime, and upload `qa_dataset.xlsx` (and `Human_Subset.xlsx` for Step 7) to the session folder before running. Outputs are written to the session folder, so download `runs/` before the session ends.

## How to run

Open `inductive_categorisation_pipeline.ipynb` from the repository folder and run **Section 0** (setup) at the start of every session. Then run the steps in order. Each step reads its inputs from `runs/<run>/` and writes its outputs there, so steps can be run in separate sessions; Steps 4 and 6 save progress after every batch and resume if interrupted.

1. **Question run.** Leave `RUN = "question"` in the main configuration.
2. **Steps 1–5.** Load and split the data, embed the items, build the discovery batches, run discovery (2 models × 5 orderings, add-only codebooks until saturation), and align and consolidate the run codebooks.
3. **Human review.** Open `runs/question/05_taxonomy/taxonomy_draft.xlsx` and follow its instructions sheet: set `keep` to Y or N, use `merge_into` to merge categories, and edit names or definitions if needed. Then run the freeze cells. The frozen codebook is what Step 6 uses.
4. **Step 6.** Assign the frozen categories to all test items with the three-model ensemble; the final label is the majority vote, and items without a majority are marked `DISPUTED`.
5. **Step 7.** Evaluate against the human labels in `Human_Subset.xlsx` (agreement, accuracy, κ, AC1, per-category F1, confusions, coverage, saturation).
6. **Answer run.** Set `RUN = "answer"` and run Steps 1–7 again. The answer run reuses the question run's train/test split and annotation subset, so run the question run's Step 1 first.

### Main outputs (per run, in `runs/<run>/`)

| Folder | Content |
|---|---|
| `01_split/` | Items with their train/test split and annotation-subset flag; `input_with_split.xlsx` |
| `02_embeddings/` | Item embeddings and near-duplicate pairs between test and train |
| `03_batches/` | Discovery batches |
| `04_discovery/` | One folder per model and ordering (codebook, provisional labels, saturation log); saturation curves and run summary |
| `05_taxonomy/` | Run agreement, relation judgments, clusters and merges, `taxonomy_draft.xlsx` for review, frozen codebook (`taxonomy_v<version>.xlsx` and `.json`) |
| `06_assignment/v<version>/` | Labels from each assignment model, `final_labels.parquet`, `labels_all_models.xlsx`, model agreement |
| `07_evaluation/v<version>/` | `evaluation_report.xlsx` |
| `llm_calls_log.jsonl` | Model, task, time and token counts for every model call |

## Reproducibility

- The train/test split and the annotation subset are fixed by `SEED = 42`. With the files in this repository, Step 1 gives 40,986 training and 10,247 test questions and the 1,025-record annotation subset.
- The open-weight models run with temperature 0 and a fixed seed. The frontier models run with the provider-default sampling settings and low reasoning effort, so discovery and assignment outputs vary between runs; this is one reason discovery is replicated across models and orderings. Results also depend on the model versions available at the time of the run.
- The human review in Step 5 is a deliberate manual step; a new run produces its own draft codebook for review.

## Using the workflow on other data

Put your Excel file next to the notebook and edit the main configuration: `INPUT_FILE`, `ID_COLUMN`, and, in `RUN_SETTINGS`, the text column, the unit name, the data description, and the categorization guidance. The system prompts stay unchanged. For Step 7, provide a labels file with an ID column and one column per annotator named `category_name_<text column>_<annotator>`.

## Supplemental Materials

The `supplemental/` folder holds the Supplemental Materials cited in the paper:

| Item | Content |
|---|---|
| Table S1 | Workflow parameters, identical for both runs |
| Table S2 | Study-specific inputs for each run (data description and categorization guidance) |
| Table S3 | Frozen codebook for information need: definitions and examples |
| Table S4 | Frozen codebook for response action: definitions and examples |
| Table S5 | Computational cost: model calls and model time by step |
| Fig. S1 | Consolidated clusters and the keep filter |
| Fig. S2 | Category-level F1 of the ensemble against the human reference |
| Fig. S3 | Main confusions between categories |

The parameters in Table S1 and the inputs in Table S2 are the values set in the notebook's configuration cells.

## Citation

If you use this code or data, please cite the paper above. Full citation details will be added on publication.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.