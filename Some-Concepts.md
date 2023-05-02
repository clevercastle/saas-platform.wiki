SaaS-Platform provides 2-layer account system, the first layer is `Workspace` . The resources in one workspace is totally isolated from other workspaces. If one user want to move/copy resource between different workspaces, he can only use the way like share to meet his requirement. In first stage, we do not support this method. 

Under the workspace layer, we introduce two concepts `user group` and `resouce group` . User group is used to represent the organization structure.

The `resource group` is the key design of the ACL control of the resource. The resource in one `resource group` use RBAC as access control rule. 

# Concepts

## User

User means one customer who use email+password (or any other login method) login to the system.

## Account

The same user in different workspace will have different account id. So the same user in different workspace are considered as different account.

*One user can have multiple accounts, but one account is belongs to one user*

## Workspace

One user can create multiple workspaces, and each workspace can have a lot of collaborators. The creator of the workspace is the `owner` of the workspace, but he can transfer ownership of the workspace to other user.

*The `owner` of the workspace can read/write all resources in the workspace.* 

## Account Group

The `owner` of the workspace can invite multiple accounts in to the workspace, and group them into different `account groups` . The account groups only represent the organization structure. It does not influence the resource permission.

*One account can only belongs to one `account group`* 

Since account group has two words, we use `department` in program to represent `account group`

*Saas platform allow nest one account group to other account group*

**For release 1.0, the platform does not support the account group**

## Resource Group

Any account (may need to have permission like resource-group-create, optional ) can create `resource group` , and the creator of the `resource group` will be the `ownwer` of the resource group. He can grant admin roles to multiple user/user groups. The resource group layer use `RBAC` permission model to manage the resource.

Any account can create resource in one `resource group` , and he will be the owner of the resource, any account in the same resource group with write permission can write the resource. 

*The supervisor of the `resource group`  owner can view all the resource in the resource group (Not included in release 1.0).*

Since account group has two words, we use `team` in program to represent `resource group`

*resource group can not be nested to other resource group*