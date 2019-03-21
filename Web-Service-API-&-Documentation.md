(Note: no pagination yet!)
***
#### URL: http://service/posts
**Accepted Methods:** GET

**Description**: Returns all posts marked as public on the server. 
***
#### URL: http://service/posts/{post_id}
**Accepted Methods:** GET

**Description**: access to a single post with id = {post_id}. 
***
#### URL: http://service/author/posts
**Accepted Methods:** GET

**Description**: Returns all posts that are visible to the currently authenticated user.
***
#### URL: http://service/author/{author_id}/posts
**Accepted Methods:** GET

**Description**:  Returns all posts made by {AUTHOR_ID} visible to the currently authenticated user.
***
#### URL: http://service/author/{author_id}/friends/
**Accepted Methods:** Not yet implemented

**Description**:  Returns a list of friends of the author with id {author_id} in the following format -
```
{
    "query":"friends",
    # Array of Author UUIDs
    "authors":[
	"http://host3/author/de305d54-75b4-431b-adb2-eb6b9e546013",
	"http://host2/author/ae345d54-75b4-431b-adb2-fb6b9e547891"
    ]}
```
***
#### URL: http://service/posts/{post_id}/comments
**Accepted Methods:** GET

**Description**:  Returns a list of the comments in a post. Currently, the user does not need to be authenticated, but the post must be public otherwise a Not Authorized exception will be raised.
*** 



#### URL: 
**Accepted Methods:**

**Description**:  
***

### API Information 
* API Spec: https://raw.githubusercontent.com/peterweckend/group-project-cmput404/master/example-article.json
* Examples of setting up API viewsets: https://www.django-rest-framework.org/api-guide/viewsets/#api-reference
* Router information (the Simple Router table is very helpful): https://www.django-rest-framework.org/api-guide/routers/
* Permissions and Authentication in Routers: https://www.django-rest-framework.org/api-guide/permissions/
* Returning Exceptions In the API: https://www.django-rest-framework.org/api-guide/exceptions/