# Deployment

This article goes over how to push to Heroku.

## Through GitHub

should be intuitive enough
todo: write this

## Through Heroku Git

In the case that deploying through GitHub integration isn't an option, deploying directly through Git is always an option.

1. Install the [Heroku CLI](https://devcenter.heroku.com/articles/heroku-cli)
2. Login to heroku through the CLI with the `heroku login` command. If you are on an SSH connection, add the `-i` flag.
3. Open a terminal and cd to your preferred directory (we are going to do a `git clone`).
4. Run `heroku git:clone -a ratatoskr-meeting-system`
5. `cd ./ratatoskr-meeting-system`
6. `git remote add origin https://github.com/worcestertechnicalhighschool/ratatoskr.git`
7. `git pull origin master`
8. `git push heroku master`
9. Wait until Heroku completes the build process (it is not done until the command finishes)
10. Repeat steps 7-9 with the same repo to deploy again if desired.


