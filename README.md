# AI flight assistant with SQLite fare lookup

Parameterized SQL queries connect a Gradio chatbot to a persistent fare table through an OpenAI tool.

[Read the notebook](main.ipynb)

## Try it

Call `get_ticket_price("London")` after seeding. Expect $799, then update a fare and repeat the lookup before rerunning the seed cells.

## Setup

Copy `.env.example` to `.env` and fill in OPENAI_API_KEY. Keep this file local.

Use an activated Python 3.11 virtual environment in the repository root. Run the cells in order.

```sh
python -m pip install -r requirements.txt
python -m jupyterlab main.ipynb
```

OpenAI requests may incur charges. Use non-sensitive inputs and check model access before running.

Fares are fixed sample values. There is no live booking service.
