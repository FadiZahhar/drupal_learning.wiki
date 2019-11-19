Welcome to the drupal_learning wiki!


http://drupal.domvp.xyz/jsonapi/node/article/?fields=[node--article]&page[offset]=1&page[limit]=3&sort=title

http://drupal.domvp.xyz/jsonapi/node/article/?fields[user--user]=name.email&include=uid

In previous tutorials we have seen how to request data from the JSON:API server. Each time we requested information about a resource, the response was the full list of the entity's fields. To improve performance in our consumer applications we can reduce the fields in the output. We can do that by providing the full list of fields the consumer cares about.

JSON:API calls this feature sparse fieldsets. In order to communicate to our Drupal JSON:API server the fields we want, we have to use the fields query string parameter.

Imagine that we want to request the title of an article, the publication date, and the name of the author. We learned in a previous tutorial that we can get both the article and the author by using the include parameter. We can do so by issuing the following request:


# Doing a filter in the api

http://drupal.domvp.xyz/jsonapi/node/article/?filter[titleFilter][condition][path]=title&filter[titleFilter][condition][value]=test

# Query by author
http://drupal.domvp.xyz/jsonapi/node/article/?filter[ourAuthor][condition][path]=uid.name&filter[ourAuthor][condition][value]=user