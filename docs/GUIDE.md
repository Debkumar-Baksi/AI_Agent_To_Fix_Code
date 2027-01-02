# Guide

## How the Code Works
The code connects to the Google Gemini API to analyze Python source code, request corrections, parse the structured output, and apply the fixed code back to the target file.

## Main Modules and Functions
- `safe_json_parse(text, fallback_code="")`: Cleans markdown formatting from the AI response and parses it into a JSON object. Returns a fallback dictionary if parsing fails.
- `fix_code(file_path)`: Reads the target Python file, sends its content to the Gemini model with a prompt instructing it to return JSON with an explanation and fixed code, prints the raw response, parses the result, and overwrites the file with the fixed code if present.

## Configuration
- Uses the `gemini-2.0-flash` model.
- Configured via `genai.configure(api_key="PASTE_YOUR_GEMINI_API_HERE")` in `agent2.py`.

## Inputs and Outputs
- **Input**: A Python source file (default targets `example.py` via `os.path.abspath("example.py")`).
- **Output**: 
  - Prints the raw response and JSON result to standard output.
  - Overwrites the input file with the corrected code.
  - Returns a dictionary containing `explanation` and `fixed_code` keys.
