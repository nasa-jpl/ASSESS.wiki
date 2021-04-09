### Description

The FastAPI service provides auto-generated documentation of our API, but here is a more in-depth summary. The API runs on Docker and is used to process incoming requests to the web application, and the Elasticsearch index.
If you would like to see these calls in action, try running the Python calls made here: [assess_api_calls.py](https://github.com/nasa-jpl/ASSESS/blob/master/api/assess_api_calls.py). Before running the script, make sure you change these lines with the correct username, password, and URL to authenticate, located in [conf.yaml](https://github.com/nasa-jpl/ASSESS/blob/a667a0610364a6cdb92d86c370f6b0bcdff226f7/api/conf.yaml#L2-L4)


### POST /recommend_text 
- Given an input of Statement of Work as text, return a JSON of recommended standards.

Example input:
```
{
  "text_field": "Airplanes are complex."
}
```
example output:
```
{"query":{
"1":{
     "id":"0f957d7ea04d430cb026d6d12d770953",
     "raw_id":"ISO/IEC 111:1991",
     "doc_number":28074,
     "description":"Example standard description.",
     "status":
     "Published",
     "technical_committee":"ISO/IEC JTC 1/SC 34",
     "sdo":{"ics":
{"raw_ics":"['35.20.10']","code":"1.1.1.19070:1991","field":"35","group":"35.240","subgroup":"35.240.30","edition":[2],"number_of_pages":[12],"section_titles":["Foreword","Introduction","1   Scope","2   Normative references","3   Definitions"],
"sections":null,"new_standard":"23892","new_field":"22474","new_group":"23304","new_subgroup":"23882","type":"standard","preview_url":"https://www.iso.org/obp/ui/#!iso:std:1111:en"}
},
     "title":"Information technology: Technology Example Title",
     "published_date":"1991-04",
     "isbn":null,
     "url":"https://www.iso.org/standard/1111.html",
     "ingestion_date":"2020-03-11 01:23:01",
     "hash":null}
},
"similarity":35.0,
"embedded_references":[]}
```

### POST /recommend_file
- Given an input of a Statement of Work as a PDF, return a JSON of recommended standards.

### POST /extract
- Given an input of a Statement of Work (SoW) as a PDF, return a JSON of extracted standards that are embedded within the SoW.

### GET /standard_info/{id}
- Given a standard ID, get standard information from Elasticsearch. ID's are the unique UUID given to each standard.
example out:
```
{"1":{"id":"A123456Z","raw_id":"ICS-TEST","doc_number":0,"description":"Testing, delete","status":"Awaiting_Removal","technical_committee":"1.2.3","sdo":{"ics":{"raw_ics":null,"code":null,"field":null,"group":null,"subgroup":null,"edition":null,"number_of_pages":null,"section_titles":null,"sections":null,"new_standard":null,"new_field":null,"new_group":null,"new_subgroup":null,"type":null,"preview_url":null}},"title":"Test Title- Delete Later","published_date":null,"isbn":null,"url":null,"ingestion_date":null,"hash":null}}
```
Each recommend endpoint returns a JSON with a list of results that are found. These have 3 keys, "query", "similarity" and "embedded_references". Query is the JSON of standards found

### GET /search/{searchq}
- Search elasticsearch using text

### PUT /add_standards
- Add standards to the main Elasticsearch index by PUTTING a JSON request here. Here is an example dummy standard we successfully add using the script:
```
{
    "id": "A123456Z",
    "raw_id": "ICS-TEST",
    "doc_number": 0,
    "description": "Testing, delete",
    "status": "Awaiting_Removal",
    "technical_committee": "1.2.3",
    "sdo": {
        "ics": {
            "raw_ics": None,
            "code": None,
            "field": None,
            "group": None,
            "subgroup": None,
            "edition": None,
            "number_of_pages": None,
            "section_titles": None,
            "sections": None,
            "new_standard": None,
            "new_field": None,
            "new_group": None,
            "new_subgroup": None,
            "type": None,
            "preview_url": None,
        }
    },
    "title": "Test Title- Delete Later",
    "published_date": None,
    "isbn": None,
    "url": None,
    "ingestion_date": None,
    "hash": None,
}
```

### POST /select_standards
- After a user selects a standard, this endpoint captures the selected standards
    into the database. Selecting a standard is an end user functionality that we define as
    a user saying that a recommended or extracted standard will be used by the user. 

### PUT /set_standards
- Set preference of standards (done by Admin). This functionality
    is for the admin to set the priority weights of a standards relevance.
