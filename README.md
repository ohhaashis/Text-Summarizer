
# Text Summarizer

A web app that summarizes text using a **T5-small** model fine-tuned on the **SAMSum** dialogue dataset. It is built with Hugging Face Transformers, PyTorch and FastAPI.

## Features

- Summarizes chats and conversations
- Handles long text by splitting it into chunks and summarizing each one
- Simple web interface
- Uses a GPU (CUDA or Apple MPS) if available, otherwise the CPU

## Project Structure

```
Text-Summarizer/
├── app.py                  # FastAPI backend
├── index.html              # Web interface
├── text_summarizer.ipynb   # Data cleaning, training and testing
├── samsum-train.csv
├── samsum-validation.csv
└── samsum-test.csv
```

## Setup

**1. Clone the repository**

```bash
git clone https://github.com/ohhaashis/Text-Summarizer.git
cd Text-Summarizer
```

**2. Create a virtual environment**

```bash
python -m venv venv
venv\Scripts\activate        # Windows
source venv/bin/activate     # macOS / Linux
```

**3. Install the dependencies**

```bash
pip install "transformers[torch]" pandas fastapi uvicorn jinja2 notebook
```

**4. Train the model**

The trained model is not included in this repository because of its size. Open `text_summarizer.ipynb` and run all cells. This creates the `saved_summary_model/` folder.

Training takes a little over an hour on a CUDA GPU and much longer on a CPU.

**5. Run the app**

```bash
uvicorn app:app
```

Open http://127.0.0.1:8000 in your browser.

## API

`POST /summarize/`

Request:

```json
{ "dialogue": "Riya: Are we meeting at 5?\nAman: Make it 6, I have a lab." }
```

Response:

```json
{ "summary": "..." }
```

## Training Details

| Setting                    | Value            |
| -------------------------- | ---------------- |
| Base model                 | `t5-small`     |
| Training examples          | about 14,700     |
| Validation examples        | 500              |
| Epochs                     | 6                |
| Batch size                 | 8                |
| Warmup steps               | 500              |
| Weight decay               | 0.01             |
| Max input / summary length | 512 / 150 tokens |

## Limitations

- The model is trained on short chats, so it is weaker on essays and articles.
- It often copies sentences from the input instead of rephrasing them.
- Long text is summarized chunk by chunk, so the result can be repetitive or disjointed.
- Text is lowercased before summarizing, so names may appear in lowercase.

## Dataset

[SAMSum Corpus](https://arxiv.org/abs/1911.12237) by Samsung R&D Institute Poland, released under the CC BY-NC-ND 4.0 license (non-commercial use).
