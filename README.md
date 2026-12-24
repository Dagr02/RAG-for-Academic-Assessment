# RAG For Academic Assessment

## Getting started
1) Open the source code in an IDE. 
2) Install the required packages (tested with Python 3.13; gensim 4.4.0 has no ready-made Windows package for Python 3.14):

```
pip install -r requirements.txt
```

### The intended workflow:
- Make sure the legislative document is present in the project root directory
- Run the extract script: `python ExtractText_HTML.py`
- Run the split script: `python SplitFiles.py`
- Run the matching script, choosing which model rates the matches:

```
python match_abstracts.py                  # local LLM (default)
python match_abstracts.py --model openai   # OpenAI model
```

The matches and ratings are saved in the `Results` folder.

The first local run downloads the model (about 2 GB). The OpenAI model needs your API key in the `OPENAI_API_KEY` environment variable. In PowerShell:

```
$env:OPENAI_API_KEY = "your-key"
```

In each: Model.py or OpenAIModel.py you can configure which model to run.
	- For OpenAIModel.py: modify model="", their models can be found online in their documentation
	- For local LLM, models3.json is the entire corpus of models available from GPT-4-ALL. 
		- On selection of model, if it doesn't exist then it will be downloaded.


