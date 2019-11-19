# More details on the following link.
https://drupalize.me/tutorial/automatic-documentation-schemata?p=3003

In this tutorial we learned to generate and explore a JSON schema for a particular resource. We used the Open API, and Open API UI modules to see a human-readable version of the schema.

In an intermediate step we learned how we can extract the schema for our resource from Schemata by making a GET request. This is interesting not only to learn about the internals of the process, but also because there are other relevant uses of the schema that are not covered in this tutorial, like:

Automated form generation.
Client side data validation.
Code auto generation.
Our end goal in this tutorial was to ease front end development by producing documentation about our resources. In many cases the URL to view the schema in ReDoc should be enough.