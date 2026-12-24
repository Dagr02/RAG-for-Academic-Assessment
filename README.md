# RAG for Academic Document Assessment

A tool that helps researchers check whether their work may fall under EU export controls on "dual-use" items: goods, software and technology that have both civilian and military uses.

The rules are in [Regulation (EU) 2021/821](https://eur-lex.europa.eu/eli/reg/2021/821/oj), which is 461 pages long. For each paper, this tool finds the most relevant sections, then asks a large language model (LLM) to rate how closely they relate and explain why. It can run fully offline with a local model, so unpublished research stays private.

This was my final-year project for a BSc in Computer Science and Software Engineering at Maynooth University (2024).

## How it works

```mermaid
flowchart LR
    A[EU regulation<br/>HTML] --> B[Extract<br/>366 sections]
    B --> C[Split into<br/>442 chunks]
    C --> D[TF-IDF index]
    E[Paper abstract] --> D
    D --> F[Top 5 matching<br/>chunks]
    F --> G[LLM rates each<br/>1 to 10 and explains]
```

| Step | Script |
|---|---|
| Extract each section (such as 0A001) from the regulation with Beautiful Soup | `ExtractText_HTML.py` |
| Split long sections into chunks of about 500 tokens, to fit the models' limits | `SplitFiles.py` |
| Find the top 5 chunks for each abstract and ask the LLM to rate them | `match_abstracts.py` |

## Results

I compared five models on 16 texts. The table shows the ones with a known answer: two news articles that should score low, and four AI-written descriptions of export-control breaches that should score high. Each number is the model's rating, from 1 to 10, for the best-matching chunk.

| Model | News articles (expected low) | Breach descriptions (expected high) |
|---|---|---|
| GPT-3.5 Turbo | 3, 2 | 10, 7, 10, 7 |
| GPT-4 | 1, 1 | 7, 2, 2, 7 |
| WizardLM 13B (local) | 5, 2 | 9, 9, 8, 8 |
| OpenOrca 7B (local) | 3, 1 | 7, 1, 7, 6 |
| Orca 2 7B (local) | 7, 9 | 7, 8, 5, 10 |

- GPT-3.5 Turbo and WizardLM separated the two groups completely on this small set.
- GPT-4 gave the clearest low scores, but rated two of the four breach descriptions as unrelated to their best match.
- Orca 2 rated the news articles as high as the breach descriptions, so it wasn't useful here.
- Speed: a full run took about 15 minutes with GPT-4, and about 5 hours with WizardLM on a PC with 32 GB of RAM and 24 GB of video memory.

The search on its own finds the right topic, but not whether a paper is a concern. For example, a review of nuclear energy materials matches section 0A001, "Nuclear reactors", with a similarity of 40%. That's why the LLM step is needed.

## Running it

You need Python 3.13. On Windows, gensim 4.4.0 has no ready-made package for Python 3.14.

```
pip install -r requirements.txt
python ExtractText_HTML.py
python SplitFiles.py
python match_abstracts.py                  # local LLM (default)
python match_abstracts.py --model openai   # OpenAI model
```

The ratings are saved in the `Results` folder. A full run makes 95 model calls (19 abstracts, 5 matches each), so it can be slow with a local model, and OpenAI charges for each call.

The first local run downloads the model (about 2 GB). To use OpenAI, set your key first. In PowerShell:

```
$env:OPENAI_API_KEY = "your-key"
```

To try another model, change its name in `Model.py` or `OpenAIModel.py`. `models3.json` lists local models available through GPT4All.

## Limitations and next steps

- **The test set is small.** Six texts with a known answer are too few to say which model is best. A larger set labelled by an export-control expert would come first.
- **TF-IDF matches words, not meaning.** Embeddings could find relevant sections that use different wording.
- **Only abstracts are checked.** Full papers would give the model more to work with.

This is a proof of concept, not legal advice.
