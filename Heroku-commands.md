### create new repository in heroku:
`git clone https://github.com/heroku/<project name>.git`

### project already exists in heroku, add your folder:
`heroku git:remote -a noobaa-alpha`

### push git changes to heroku:
`git push heroku master`

### show heroku logs with tail:
`heroku logs --tail`

### show heroku logs last X lines:
`heroku logs -n X`

### restart heroku:
`heroku ps:restart`

### force npm install
`heroku run npm install`