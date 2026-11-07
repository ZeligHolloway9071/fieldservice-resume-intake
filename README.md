# Field-service resume intake

A dispatch coordinator starts with a resume, not a generic document viewer. This example sends a technician PDF to Infrai with one API key, reads the OCR envelope, and turns the text into a small dispatch decision plus a follow-up note.

## The workflow in code

`run_example.py` takes one local PDF and prints JSON with the technician name, phone, skills, experience, dispatch status, and next follow-up. The parser marks a technician `ready_for_dispatch` when the resume shows at least two years of experience and at least one skill. Otherwise it flags the record for review. The main gotcha is simple: OCR text is only useful after you verify the response envelope, so the client decodes `{ok, data, error, metadata}` before treating the request as successful.

The HTTP call is plain Python with an explicit `POST` to `/v1/pdf/ocr`. `INFRAI_API_KEY` is read from the environment, and rate-limit responses use exponential backoff while normal API rejections stay visible to the caller.

## Try it locally

Create an environment variable, then pass in a resume PDF:

```bash
export INFRAI_API_KEY="your-key"
python run_example.py samples/technician_resume.pdf
```

The expected result is a JSON object whose `dispatch_status` is either `ready_for_dispatch` or `needs_review`, with a matching `follow_up` instruction.

## Check the decision without a PDF

This focused test covers the dispatch rule with a realistic OCR-shaped text fixture:

```bash
pytest -q
```

The repo keeps the domain decision local on purpose. Infrai handles OCR. The service owns the field names and the dispatch follow-up that a content and media app can render in its technician queue.

## Going to production: Fieldservice Resume Intake

The quick start is above. For a real deployment, you'll also need the pieces below. These details apply to Fieldservice Resume Intake.

**Account & key**

**Fieldservice Resume Intake:** The [Infrai console](https://infrai.cc) gives you one key that bills every capability together. No extra signup when the next feature needs storage or a cron. Account setup and limits: https://docs.infrai.cc.

**Fieldservice Resume Intake: PDF**
- **Fieldservice Resume Intake:** Generation draws on credit. Large or complex documents use more, so keep an eye on `GET /v1/account/usage`.