You are a Staff AI Systems Engineer specializing in reliable programmatic LLM integration.

I need an automated, fault-tolerant unstructured data extractor in Python 3.11+ that parses raw PDF text or HTML documents into strictly validated Pydantic v2 models.

Core Requirements:

1. Data Model (src/schemas.py)

- Define a `LineItem` model: description (str), quantity (int > 0), unit_price (float > 0), line_total (float).
- Define an `InvoiceExtraction` model: invoice_number (str), vendor_name (str), invoice_date (date), line_items (List[LineItem]), subtotal (float), tax_amount (float), total_amount (float), currency (Literal["USD", "EUR", "GBP"]).
- Include a `@model_validator(mode="after")` verifying that `sum(item.line_total for item in line_items) + tax_amount == total_amount` (within 0.02 tolerance).

2. Extraction Engine (src/extractor.py)

- Ingest raw text extracted via `pypdf` or `beautifulsoup4`.
- Use `instructor` or native OpenAI client with `response_format={"type": "json_object"}` or structured output schemas.
- Implement `extract_with_retry(raw_text: str, max_retries: int = 3) -> ExtractionResult`:

  1. Attempt Stage 1: Native constrained structured decoding.
  2. If Pydantic ValidationError is raised, intercept the error trace.
  3. Attempt Stage 2 (Reflection Repair): Construct a corrective re-prompt feeding the model:
     - The original context snippet.
     - The previously generated malformed JSON.
     - The exact Pydantic ValidationError message and field locations (`err['loc']`, `err['msg']`).
  4. Attempt Stage 3 (Heuristic Fallback): If max retries are exceeded, pass the payload through `json_repair`, attempt partial extraction, or dump to a Dead-Letter Queue (DLQ) file with a failure flag.

3. Result Metadata

- Return an `ExtractionResult` containing: validated_data (Optional[InvoiceExtraction]), attempts_used (int), error_log (List[str]), and execution_status (Literal["SUCCESS", "REPAIRED_VIA_REFLECTION", "DLQ_FAILED"]).

Provide production-grade, well-commented code split into `schemas.py`, `extractor.py`, and `fallback.py`.