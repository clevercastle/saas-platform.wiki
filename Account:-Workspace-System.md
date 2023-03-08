# `user` and `workspace`

**User** represents one customer who logins with `username+password` or `google login`....

**Workspace** represents one unit which can hold the resources. Resources in different workspace are isolated from each other.

After one user login successfully, he/she should choose the workspace which he/she want to act in this time. Then all actions will take effect just in the chosen workspace.  

One user can be belong to multiple workspace and one workspace can have multiple users in it.

## Register one new user
When one customer register one new account, the system will automatically create one user and one `default` workspace which is bind to the user. This workspace is the user's default workspace. The user's default workspace is very special. You cannot add other user to it or remove the current user from the workspace. This workspace has same lifetime as the user. If the user is removed from the system , the default workspace will be removed from the system either.

## Create one new workspace
One user can create a lot of workspace, and then the user can invite other users to this workspace. The user who creates the workspace will automatically become the workspace's admin. But the user can assign the admin role to other user in the workspace.

## Delete the workspace
