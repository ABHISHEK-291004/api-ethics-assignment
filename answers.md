## Task 1 — PII Classification and Handling

The dataset contains both direct and indirect personally identifiable information (PII). Each field is classified and handled as follows:

1. full_name  
Type: Direct PII  
Action: Drop  
Reason: Full name directly identifies a person, so it should be removed before sharing data.

2. email  
Type: Direct PII  
Action: Drop  
Reason: Email is a unique identifier and can be used to contact individuals, so it should not be shared.

3. date_of_birth  
Type: Indirect PII  
Action: Mask  
Reason: Date of birth can help identify a person when combined with other data, so only partial information (like year) should be kept.

4. zip_code  
Type: Indirect PII  
Action: Mask  
Reason: Zip code can narrow down location, so it should be generalized (e.g., first 3 digits only).

5. job_title  
Type: Indirect PII  
Action: Keep (or generalize)  
Reason: Job title does not directly identify a person but may need slight generalization.

6. diagnosis_notes  
Type: Sensitive Data  
Action: Pseudonymize / Clean  
Reason: It may contain personal or sensitive health information, so identifying details should be removed before sharing.

## Task 2 — Ethical and TOS Violations

### Issue 1: Hardcoded API Key

Problem:
The API key is written directly in the code, which is insecure and may violate API usage policies.

Solution:
Store the API key in an environment variable instead of hardcoding it.

Corrected Code:

```python
import os
import requests

API_URL = "https://healthstats-api.example.com/records"
API_KEY = os.getenv("API_KEY")

response = requests.get(API_URL, params={"page": 1, "key": API_KEY})

import time

records = []

for page in range(1, 11):  
    response = requests.get(API_URL, params={"page": page, "key": API_KEY})
    data = response.json()
    records.extend(data["results"])
    
    time.sleep(1)  


save_to_database(records)