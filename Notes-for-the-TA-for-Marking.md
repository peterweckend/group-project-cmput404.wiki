## Setup for TA
- _format: username/password_ 
- **Account for TA**: tauser/tauser (this user also has access to the admin panel). This account's credentials can also be used in basic auth for API requests.
- **TAUser currently has friend requests from**: connecitfy/connectify, ben/ben
- **FOAF**: james/james is friends with ben/ben but not TAUser, so you can test FOAF with those accounts

## Misc. Information
- Unit tests: We run our unit tests by calling `python project404_t8/manage.py test API` from `pathToRepo/group-project-cmput404/backend`. Unit tests are located [here.](https://github.com/peterweckend/group-project-cmput404/blob/master/backend/project404_t8/API/tests.py)
    - Additionally, you can see our travis build output (which automatically runs unit tests) [here.](https://travis-ci.com/peterweckend/group-project-cmput404)


## Known issues related to compatibility
- Its possible that after we populate our website with sample data for you to easily check privacy requirements that our connected groups will spam us with github stream posts
    - in this scenario just scroll down to the bottom of the page to see your nice example posts, or create your own that will appear at the top of the stream
- Our AJAX functionality allows you to accept/deny friend requests and update the UI without needing to refresh the page. They do this by calling an additional internal API endpoint we created with AJAX. We have discovered that a small subset of browsers (particularly those with anti-script/anti-tracker browser extensions, ex: privacy badger) seem to have issues with CORS while using our friend request AJAX buttons, and you might need to disable some of your anti-script/anti-tracker browser extensions if you're using any.
    - if that *still* doesn't work, then just add the requesting friend manually (ie here: https://connectifyapp.herokuapp.com/addFriend/), either by username if it is a connectify user, or by UUID if it is a foreign user, making sure to check the "Add a remote author" checkbox. This will allow you to accept friend requests.
- There are some issues with images not being saved after Heroku redeploys, so if there are any missing image placeholders that's why
- Feel free to send an email to any of us if you have any further questions. Our CCIDs: cjlee, jv, pweckend, toluwani, bhlewka.

### More information about connectivity with other groups [here.](https://github.com/peterweckend/group-project-cmput404/wiki/Web-Service-API-&-Documentation)

## Notes for us to do before the submission deadline
- A few public posts with pics
- A few friends only posts on ben, connectify
- A few foaf posts on james for TAUser to see