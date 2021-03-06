We run Elasticsearch in a Docker container. The following mapping is the scheduled schema we plan to use for the next iteration of the database. We are currently working on updating the mapping for all items in the database.
```
{
	"mappings": {
		"properties": {
			"raw_id": {
				"type": "text"
			},
			"id": {
				"type": "text"
			},
			"description": {
				"type": "text"
			},
			"status": {
				"type": "text"
			},
			"technical_committee": {
				"type": "text"
			},
			"sdo": {
				"type": "text"
			},
			"title": {
				"type": "text"
			},
			"published_date": {
				"type": "date"
			},
			"isbn": {
				"type": "text"
			},
			"url": {
				"type": "text"
			},
			"ingestion_date": {
				"type": "date"
			},
			"hash": {
				"type": "text"
			}
		}
	}
}
```