# Literal and Figurative Interpretation of English Idioms Using OLMo 3 7B Instruct

## 1. Project Overview

This project investigates how accurately an open large language model (LLM) can distinguish between literal and figurative uses of English idiomatic expressions in context.

The focus is on whether the model can use contextual information to identify the intended meaning of an expression without relying only on its conventional idiomatic meaning.

The project also analyses whether providing labelled examples through few-shot prompting improves classification performance compared with zero-shot prompting.

## 2. Research Question

**How accurately can OLMo 3 7B Instruct distinguish between literal and figurative uses of English idiomatic expressions, and how does few-shot prompting affect its performance?**

## 3. Model Selection

The selected model is **OLMo 3 7B Instruct**, developed by the Allen Institute for AI (Ai2).

The model was chosen because of its publicly available weights, training resources, and documentation. Its instruction-following capabilities make it suitable for a text classification task.

The model will be run locally using **Ollama**.


## 4. Dataset

The project will use a manually annotated dataset of **100 English sentences** based on **25 idiomatic expressions** that allow both literal and figurative interpretations.

Each expression will be represented by four sentences:

- One clear literal context
- One less explicit literal context
- One clear figurative context
- One less explicit figurative context

This will result in a balanced dataset of **50 literal and 50 figurative examples**.

Each sentence will be manually annotated with one of two labels:

- **LITERAL:** The expression is used in its literal meaning.
- **FIGURATIVE:** The expression conveys an idiomatic or figurative meaning.

The contexts will vary in how clearly they indicate the intended interpretation. Less explicit contexts will still be designed to allow a reasonably clear distinction between literal and figurative meanings.

The final selection of expressions, data sources, and annotation procedure will be documented during the project.

## 5. Experimental Methodology

The experiment will compare two prompting strategies:

### Zero-shot Prompting

The model will receive an instruction to classify the target expression without being given examples of correct classifications.

### Few-shot Prompting

The model will receive the same classification instruction together with several labelled examples.

Both strategies will be evaluated using the same test sentences. Few-shot examples will be kept separate from the test data.

The same few-shot examples will be used in the same order for each test sentence. Each classification will be performed in an independent session to prevent previous interactions from influencing the results.

The model will be instructed to return one of two labels: `LITERAL` or `FIGURATIVE`.

The prompts will be tested and refined iteratively. Any changes and the reasons behind them will be documented to make the experimental process transparent and reproducible.

## 6. Tools and Automation

The experiment will use:

- **OLMo 3 7B Instruct** as the language model.
- **Ollama** for running the model locally.
- **Python** for the planned automation of model requests, storage of responses, and evaluation of predictions.
- **GitHub** for project documentation and version control.

The Python implementation will be developed during the experimental stage. Model settings and prompt versions will be documented to support reproducibility.

## 7. Evaluation

The model's predictions will be compared with the manually assigned reference labels.

The planned evaluation includes:

- Classification accuracy
- Precision, recall, and F1-score
- Comparison of zero-shot and few-shot prompting
- Qualitative analysis of incorrect classifications

Particular attention will be paid to cases in which the model incorrectly identifies a literal use as figurative or vice versa.

## 8. Planned Workflow

1. Select English idiomatic expressions that allow both literal and figurative interpretations.
2. Collect or construct suitable example sentences.
3. Create and manually annotate the dataset.
4. Develop zero-shot and few-shot prompts.
5. Automate model requests using Python and Ollama.
6. Record the model's responses and relevant settings.
7. Compare model predictions with the reference labels.
8. Analyse the results and document the findings.

## 9. Repository Structure

The project will be organised into the following directories:

- `data/` - Dataset and reference annotations.
- `prompts/` - Prompt templates and their revisions.
- `code/` - Python scripts for running the experiment and evaluating results.
- `outputs/` - Model responses and experiment logs.
- `analysis/` - Evaluation results, tables, and visualisations.

The necessary files will be added to these directories as the project progresses.

## 10. Current Project Status

**Planning stage - November 2026**

OLMo 3 7B Instruct has been installed locally using Ollama.

Two preliminary examples involving the expression *break the ice* have been tested successfully, one with a figurative meaning and one with a literal meaning.

These initial tests confirmed that the model can run locally and follow the requested output format. They are not part of the systematic evaluation.

The main dataset, automated experiments, and analysis are still in preparation.

## 11. References and Resources

- [OLMo 3 7B Instruct - Hugging Face](https://huggingface.co/allenai/Olmo-3-7B-Instruct)
- [OLMo 3 - Allen Institute for AI](https://allenai.org/blog/olmo3)
- [Ollama](https://ollama.com/)
- [Ollama Experiments - Example GitHub Repository](https://github.com/HeyItsBATMAN/ollama-experiments)
