### Description

The FastAPI service provides auto-generated documentation of our API, but here is a more in-depth summary. The API runs on Docker and is used to process incoming requests to the web application, and the Elasticsearch index.
If you would like to see these calls in action, try running the Python calls made here: [assess_api_calls.py](https://github.com/nasa-jpl/ASSESS/blob/f6a9e16bd691a8063a9731b5269c7c02125d5360/api/assess_api_calls.py). Before running the script, make sure you change these lines with the correct username, password, and url to authenticate, located in [conf.yaml](https://github.com/nasa-jpl/ASSESS/blob/6a736b38ca9df6550cd9ac729eed864d5b75c8b0/api/conf.yaml#L2-L4)


### POST /recommend_text 
- Given an input of Statement of Work as text, return a JSON of recommended standards.

Example input:
```
{
  "text_field": "Airplanes are complex."
}
```

### POST /recommend_file
- Given an input of a Statement of Work as a PDF, return a JSON of recommended standards.

### POST /extract
- Given an input of a Statement of Work (SoW) as a PDF, return a JSON of extracted standards that are embedded within the SoW.

### GET /standard_info/{standard_id}
- Given a standard ID, get standard information from Elasticsearch.

### GET /search/{searchq}
- Search elasticsearch using text

### PUT /add_standards
- Add standards to the main Elasticsearch index by PUTTING a JSON request here.

### POST /select_standards
- After a user selects a standard, this endpoint captures the selected standards
    into the database. Selecting a standard is an end user functionality that we define as
    a user saying that a recommended or extracted standard will be used by the user. 

### PUT /set_standards
- Set preference of standards (done by Admin). This functionality
    is for the admin to set the priority weights of a standards relevance.
