The ABE API documentation is [[here|https://abe.olin.build/docs]]. This describes the [REST](https://en.wikipedia.org/wiki/Representational_state_transfer#Relationship_between_URL_and_HTTP_methods) (HTTP) endpoints. There's a lot hidden in this page; click on a resource row ("events", "labels", etc.) to see its methods; click on a method to see it's description. Click on “Models” to see documentation for each of the models.

This page is an interactive documentation page created via [Swagger](https://swagger.io/): you can “Try it out” to perform an operation from within the web page. Most of the APIs (the ones with locks) require that you sign in to use them. Click the “Authorize” button at the top of the page to sign in.

[Postman](https://www.getpostman.com/) is a desktop application for testing APIs.
<https://abe-api.olin.build/docs/postman.json> specifies ABE's API as a Postman collection.
Use this with Postman's Import > “Import from Link”.

API calls that retrieve non-public data, or modify data, required authentication.
See the documentation on [[User Authentication|User-Authentication]].