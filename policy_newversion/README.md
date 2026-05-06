# Standalone JSON-only Caption Checker

## What this is
`run_prompt_return_json.py` is a **single-file** runner that:
- takes caption input from `input_text = """..."""` inside the file
- fetches policy rules from Supabase (`thai_law` + `meta_policy`)
- builds `RULES_BLOCK` and `QUICK_REFERENCE_BLOCK`
- calls Gemini once
- prints **valid JSON only** to stdout

## Required environment variables
- `GEMINI_API_KEY`
- `SUPABASE_URL`
- `SUPABASE_SERVICE_KEY` (or `SUPABASE_KEY`)

Optional:
- `GEMINI_MODEL_ID` (default: `gemini-2.5-flash`)

## Run
1) Open `run_prompt_return_json.py`
2) Paste caption into:
   - `input_text = """paste here"""`
3) Run:

```bash
python run_prompt_return_json.py
```

It will print JSON to stdout. No files are written.

