Welcome to the topkek-server wiki!

## Things to do
### topkek-server
1. Edit form view for Flask-Security endpoints (see https://pythonhosted.org/Flask-Security/customizing.html#forms and https://github.com/mattupstate/flask-security/blob/develop/flask_security/forms.py). All validation and logic can be edited with custom form views. `username` must be added to the register form. `username` should also be usable for login, not just email. 
2. Update configuration for user management endpoints to match current configuration (/login/api/login, I think?)
### topkek-frontend
1. Set up registration components. We are ignoring email validation for now.
2. Set up navbar. There should be a navbar at the top of the app page with subtabs for different pages in the app. https://www.npmjs.com/package/react-nav-bar looks pretty good. Maybe https://fraserxu.me/react-dropdown/. More stuff will have to be added to the state manager.
3. Merge the `login`, `app`, and `admin` apps into one app. Let it be called `app`, I suppose. `admin` should be easy, it is a stub. The `common` library can be eliminated. The login and registration pages will become components that are navigable. There should be a stub `admin` tab for now.
4. Get the currently logged in user available to react. This is more logical now because login is done in the same react context as the rest of the app. It looks like the login endpoint returns the form JSON, so we can store it. We may have to figure out a better way to do listening to state change. Maybe a generic `State` class with `ChallengeState`, `UserState` objects which use it via composition? I'm told composition is a pretty JS thing to do. 
### Deployment
1. Set up Travis CI https://docs.travis-ci.com/user/tutorial/
2. Carefully consider the best deployment area. AWS sounds convenient but run the numbers on pricing. Maybe a box with virtualbox or something would be better. 
2. Two environments are required, `staging` and `production`. 2 VMs that run all the services required should be enough for now.