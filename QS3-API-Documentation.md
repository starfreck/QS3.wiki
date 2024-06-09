# QS3 API Documentation
## Base URL

The base URL for all endpoints is the value of $_ENV['BASE_URL'].
Headers

For POST, DELETE, and PUT requests, an API key must be provided in the Authorization header.

## Endpoints
1. POST /

    **Uploads a file to the server.**

    Headers: Authorization: <API_KEY>
    Form Data: fileToUpload: <FILE>
    Responses:
        200: The file has been uploaded. Returns a JSON object with the URL of the uploaded file.
        400: No file uploaded.
        413: File size exceeds maximum limit.
        500: There was an error uploading your file.

2. DELETE /

    **Deletes a file from the server.**

    Headers: Authorization: <API_KEY>
    Query Parameters: filename: <FILENAME>
    Responses:
        200: File deleted successfully.
        400: No filename provided.
        404: File not found.

3. GET /

    **Downloads a file from the server or gets server info if no filename is provided.**

    Query Parameters: filename: <FILENAME>
    Responses:
        200: Returns the file for download or a JSON object with server info.
        404: File not found.

## Notes

Please beware that the PUT and PATCH methods are not implemented yet. If required, you can add them following the same structure.

Remember to replace <API_KEY>, <FILE>, and <FILENAME> with your actual API key, file data, and filename, respectively. Also, the server responses are JSON objects, so you might want to handle them accordingly in your client-side code.

This is a basic documentation. Depending on your needs, you might want to add more details like error codes, rate limits, etc. Also, consider using a tool like Swagger or Postman to create a more interactive and user-friendly API documentation.