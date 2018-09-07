# AnalysisServer API Endpoints
Latest Revision: September 7th, 2018

## Ping
- Type: GET
- URL: `/ping`
- Description: tests the connection to the server using a ping-pong response
- Required Params: none
- Required Body: none
- Example API Call: `/ping`
- Example Body: N/A
- Return: the word "pong"

## Add Document
- Type: POST
- URL: `/addDocument`
- Description: adds a single document to the database
- Required Params: none
- Required Body: `Document` object JSON
- Example API Call: `/addDocument`
- Example Body:
```java
{
	"title": "Document title",
	"url": "www.example.com/test",
	"content": "This is the content"
}
```
- Return: a 200 response if successful, a 400 response if the `Document` object could not be parsed, a 500 response otherwise

## Get Document By URL
- Type: GET
- URL: /getDocumentByUrl
- Description: retrieves a single document from the database by its URL
- Required Params: `url`
- Required Body: none
- Example API Call: `/getDocumentByUrl?url=www.example.com/test`
- Example Body: N/A
- Return: `Document` object JSON, a 400 response if the URL was not provided