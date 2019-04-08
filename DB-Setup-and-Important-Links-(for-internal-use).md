Travis: https://travis-ci.com/peterweckend/group-project-cmput404

Heroku: https://dashboard.heroku.com/apps/connectifyapp
***
# Setting up after a database reset:
## Create the heroku admin user:
heroku run python backend/project404_t8/manage.py createsuperuser -a connectifyapp

## Add the following server objects:
### Host | Username | Password
* https://connectifyapp.herokuapp.com  |  local  |  local
* https://frandzone.herokuapp.com  |  cmput404team8  |  qwertypoiu
* https://social.hydrated.app/api  |  https://connectifyapp.herokuapp.com/  |  1
* https://connectify-cl.herokuapp.com | connectify | connectify
* https://young-plains-33934.herokuapp.com/api | Prince123 | ualberta123
* https://newpee.herokuapp.com/api | connectify1 | group8pass

## Create the following new users from the sign up page:
username group1, password group1

username group9, password group9

username local, password local

username group3, password group3


***
***
***



### Unrelated notes

85e9098c2a714b94ba41c7b5c67323d5	http://127.0.0.1:8000	local	local
85e9098c2a714b94ba41c7b5c67323d4	https://social.hydrated.app/api	group1	group1
85e9098c2a714b94ba41c7b5c67323d3	https://connectifyapp.herokuapp.com	local	local
85e9098c2a714b94ba41c7b5c67323d1	https://frandzone.herokuapp.com	other	other
                                        https://frandzone.herokuapp.com cmput404team8 qwertypoiu
https://social.hydrated.app/api	group1	group1
https://connectifyapp.herokuapp.com	local	local
