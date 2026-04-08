# API Ethics Assignment

## Task 1 — Classify and Handle PII Fields

| Field | Type of PII | Action | Justification |
|------|-------------|--------|--------------|
| full_name | Direct PII | Drop | Directly identifies an individual; not required for research. |
| email | Direct PII | Drop | Unique identifier; high privacy risk. |
| date_of_birth | Indirect PII | Mask (keep year/age) | Can identify individuals when combined with other data. |
| zip_code | Indirect PII | Mask (partial ZIP) | Full ZIP may allow re-identification. |
| job_title | Indirect PII | Generalize | Rare roles may identify individuals. |
| diagnosis_notes | Sensitive Data | Pseudonymize | May contain identifiers; clean and anonymize text. |

---

## Task 2 — Ethical & TOS Violations

### Violation 1: Hardcoded API Key

**Problem:**  
API key is exposed in the code, which is insecure and may violate Terms of Service.

**Fix:**
```python
import os
import requests

API_URL = "https://healthstats-api.example.com/records"
API_KEY = os.getenv("API_KEY")

records = []
for page in range(1, 101):
    response = requests.get(API_URL, params={"page": page, "key": API_KEY})
    data = response.json()