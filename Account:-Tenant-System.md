The only concept which can hold the resource is `tenant`, 

# `user` vs `tenant`

**User** represents one customer who logins with `username+password` or `google login`....

**Tenant** represents one unit which can hold the resources. Resources in different tenant are isolated from each other.

After one user login successfully, he/she should choose the tenant which he/she want to act as this time. Then all actions will take effect just in the chosen tenant.  

One user can be belong to multiple tenant and one tenant can have multiple users in it.

## Register one new user
When one customer register one new account, the system will automatically create one user and one `default` tenant which is bind to the user. This tenant is the user's default tenant. The user's default tenant is special. You cannot add other user to it or remove the current user from the tenant. This tenant has same lifetime as the user. If the user is removed from the system , the default tenant will be removed from the system either.

## Create one new tenant
One user can create a lot of tenant, every tenant 