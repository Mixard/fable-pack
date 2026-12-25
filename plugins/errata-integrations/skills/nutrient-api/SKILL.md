---
name: nutrient-api
description: Use when converting, OCRing, extracting, redacting, watermarking, signing, or form-filling documents with the Nutrient DWS API. Covers the /build endpoint, instructions JSON schemas, redaction presets, OCR language codes, and the hosted MCP server.
---

# Nutrient DWS Processor API

Commercial document-processing API. API key from https://dashboard.nutrient.io/sign_up/?product=processor (free tier available).

```bash
export NUTRIENT_API_KEY="pdf_live_..."
```

Every operation is a multipart POST to `https://api.nutrient.io/build` with:
- one or more file fields (field name referenced by the instructions), and
- an `instructions` JSON field: `{"parts": [...], "actions": [...], "output": {...}}`.

Supported inputs: PDF, DOCX, XLSX, PPTX, DOC, XLS, PPT, PPS, PPSX, ODT, RTF, HTML, JPG, PNG, TIFF, HEIC, GIF, WebP, SVG, TGA, EPS. Default output is PDF unless `output.type` says otherwise.

## Convert

```bash
# DOCX -> PDF
curl -X POST https://api.nutrient.io/build \
  -H "Authorization: Bearer $NUTRIENT_API_KEY" \
  -F "document.docx=@document.docx" \
  -F 'instructions={"parts":[{"file":"document.docx"}]}' \
  -o output.pdf

# PDF -> DOCX
curl -X POST https://api.nutrient.io/build \
  -H "Authorization: Bearer $NUTRIENT_API_KEY" \
  -F "document.pdf=@document.pdf" \
  -F 'instructions={"parts":[{"file":"document.pdf"}],"output":{"type":"docx"}}' \
  -o output.docx

# HTML -> PDF (note: parts entry uses "html", not "file")
curl -X POST https://api.nutrient.io/build \
  -H "Authorization: Bearer $NUTRIENT_API_KEY" \
  -F "index.html=@index.html" \
  -F 'instructions={"parts":[{"html":"index.html"}]}' \
  -o output.pdf
```

## Extract text and tables

```bash
# Plain text (returned inside JSON)
-F 'instructions={"parts":[{"file":"document.pdf"}],"output":{"type":"json-content","plainText":true,"tables":false}}'

# Tables as Excel
-F 'instructions={"parts":[{"file":"document.pdf"}],"output":{"type":"xlsx"}}'
```

## OCR

```bash
curl -X POST https://api.nutrient.io/build \
  -H "Authorization: Bearer $NUTRIENT_API_KEY" \
  -F "scanned.pdf=@scanned.pdf" \
  -F 'instructions={"parts":[{"file":"scanned.pdf"}],"actions":[{"type":"ocr","language":"english"}]}' \
  -o searchable.pdf
```

`language` accepts ISO 639-2 codes (`eng`, `deu`, `fra`, `spa`, `jpn`, `kor`, `chi_sim`, `chi_tra`, `ara`, `hin`, `rus`, ...) or full names (`english`, `german`). 100+ languages; full table: https://www.nutrient.io/guides/document-engine/ocr/language-support/

## Redact

Two steps: `createRedactions` actions mark regions, then one `applyRedactions` action removes the content. Without the second step nothing is removed. Common strategies: `preset` and `regex`; multiple `createRedactions` actions can be chained before it.

```bash
# Preset-based (SSN + email)
-F 'instructions={"parts":[{"file":"document.pdf"}],"actions":[
  {"type":"createRedactions","strategy":"preset","strategyOptions":{"preset":"social-security-number"}},
  {"type":"createRedactions","strategy":"preset","strategyOptions":{"preset":"email-address"}},
  {"type":"applyRedactions"}]}'

# Regex-based
-F 'instructions={"parts":[{"file":"document.pdf"}],"actions":[
  {"type":"createRedactions","strategy":"regex","strategyOptions":{"regex":"\\b[A-Z]{2}\\d{6}\\b"}},
  {"type":"applyRedactions"}]}'
```

Presets: `social-security-number`, `email-address`, `credit-card-number`, `international-phone-number`, `north-american-phone-number`, `date`, `time`, `url`, `ipv4`, `ipv6`, `mac-address`, `us-zip-code`, `vin`.

## Watermark

```bash
-F 'instructions={"parts":[{"file":"document.pdf"}],"actions":[
  {"type":"watermark","text":"CONFIDENTIAL","width":"50%","height":"20%","fontSize":72,"opacity":0.3,"rotation":315}]}'
```

Text watermarks require `width` and `height` (points or percentage string). `rotation` is in counterclockwise degrees.

## Digital signature

Signing is a separate endpoint, `/sign`, not a `/build` action. Parts are `file` (the PDF) and `data` (signing parameters as JSON; `{}` gives an invisible signature).

```bash
curl -X POST https://api.nutrient.io/sign \
  -H "Authorization: Bearer $NUTRIENT_API_KEY" \
  -F "file=@document.pdf" \
  -F 'data={}' \
  -o signed.pdf
```

## Fill PDF forms

Form filling applies an Instant JSON file with `formFieldValues`, uploaded as its own multipart field:

```json
{
  "format": "https://pspdfkit.com/instant-json/v1",
  "formFieldValues": [
    {"name": "name", "type": "pspdfkit/form-field-value", "v": 1, "value": "Jane Smith"},
    {"name": "email", "type": "pspdfkit/form-field-value", "v": 1, "value": "jane@example.com"}
  ]
}
```

```bash
-F "form.json=@form.json" \
-F 'instructions={"parts":[{"file":"form.pdf"}],"actions":[{"type":"applyInstantJson","file":"form.json"}]}'
```

`name` matches the PDF form field name.

## MCP server

Nutrient hosts the MCP server at `https://mcp.nutrient.io/mcp` (HTTP transport, browser sign-in with a Nutrient account; no API key or sandbox path). The local `@nutrient-sdk/dws-mcp-server` npm package is no longer supported.

```bash
claude mcp add --transport http --scope user nutrient https://mcp.nutrient.io/mcp
# then run /mcp, select nutrient, and authenticate
```

## Links

- API playground: https://dashboard.nutrient.io/processor-api/playground/
- Docs: https://www.nutrient.io/guides/dws-processor/
