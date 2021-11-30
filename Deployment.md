# Backend Deployment

There are two ways to deploy the backend to remote, one via docker and one via direct push to Heroku. We have configured an automatic GitHub action which deploys to Heroku after you merge anything to the main branch. Here, we will show you how to deploy it from your local machine.
* Create an account on Heroku and install heroku-cli.
* Make sure you have installed all the packages from requirements.txt
* Run the following command inside your repository `heroku create name-of-your-app`
* Now we will set Heroku to use this remote app with following command `heroku git:remote -a name-of-your-app`
* As both our frontend and backend are in a single project, we will have to deploy only backend directory, which can be done with help of following command `git subtree push --prefix backend heroku main`.
* Voilà, that's it, this will deploy your project to the app which you just created. You can use the following command for checking the logs `heroku logs --tail`