Once a user is authenticated (logged in) , they should have read access to all of the objects (Nodes, NodeGroups, Drives, NetworkInterfaces, etc).  In order to update, create, or destroy objects the user will need to have the proper permissions granted.

## Permissions

* **Admin** - allows create, update & destroy privileges. 
* **Create** - allows only creation of an object.  This can only be granted globally or to an entire object class, and not per instance.
* **Update** - allows updates to an object.  This can be granted to an entire object class, globally, or per instance.
* **Destroy** - allows deletion of an object.  This can be granted to an entire object class, globally, or per instance.

Permissions are granted on the following levels:

* **Global** - applies to ALL (object classes, object instances).  Global privileges are set in the user's Account view *or* in an AccountGroup view.  Global 'admin' privileges can only be granted by other users who already have global admin privilege.
* **Class** - applies to all instances of an object class.  For example, granting 'update' permission to the Node class will give you the ability to update any node.
* **Instance** - applies to an individual object.  For example, granting 'update' permission to 'server1' node, will only give you the permission on that single node.  
* **Attribute** - can apply to either an entire class or selected number of instances.  You can *restrict* permissions to a specific set of attributes of an object or objects.  For example, you can grant a user the permission to only be able to update the 'status' attribute of a node.  Or you can grant a user the permission to only be able to change the 'description' and 'tags' of a node_group.  Note that attribute level permissions are only available when granting the 'UPDATER' privilege (not available to the 'creator','admin' or 'destroyer' privileges).  Also note that if you do not specify any attributes to restrict the permission to, the default is to allow the user to be an updater for all attributes.  As soon as you restrict to a select attribute(s), the user will ONLY be able to update those specified attributes.

## Assignments/Associations

nVentory allows you to create relationships between many different classes of objects.  Such as creating a relationship for node 'server1' to a node_group 'unix servers'.  In order to create this relationship, the end user will need to have either 'update' or 'admin' permission to 'server1' as well as 'unix servers', otherwise access will be denied.  Associations are generally assigned in the view for either object you're trying to create a relationship for.  If the end user has 'update'|'admin' privilege to the entire Node Class as well as the entire NodeGroup Class, this means they'll have the permissions to create a relationship between any node to any node_group.  They'd also be able to create any node_group to node_group association.

## Granting Permissions

* **Global** - global permissions are granted to either an account or account_group.  When you visit an account or account_group view, the 'add global role' button will allow you to grant these global permissions.  You can only grant global permissions to other user accounts if your account already has the global 'admin' permission role.
* **Class** - Visiting a class base view (Example: http://servername/nodes), at the bottom of the page will provide a 'Permissions' link that will allow you to view or grant permissions to other user accounts or account_groups.   This link will only show up if you have 'admin' permissions to the class.  You can only grant class level permissions to other user accounts if you already have 'admin' permissions to the class (or global), on your user account.
* **Instance** - Visiting the object's instance view (Example http://servername/nodes/1), at the bottom of the page will provide a 'Permissions' link that will allow you to view or grant permissions to other user accounts or account_groups.  Again, this link will only show up if you have 'admin' permissions to the object or the object's class.  You can only grant permissions to other user accounts if you already have 'admin' permission to this instance, or object class, or globally, on your user account.

## Inheritance

* **AccountGroup**

nVentory allows you create groups of accounts, called 'account_groups'.  This will ease efforts of managing permissions by allowing you to grant a permission to an account_group instead of granting it to many individual accounts.  For example, you can add 15 user accounts to an account_group 'Administrators', then grant the account_group 'admin' permission which will automatically allow all 15 account_groups to inherit the permission.  You can also assign account_groups to each other, creating complex nested account_group relationships.   For example, you can create a top level account_group 'Administrators', and assign 'System Administrators' & 'Database Administrators' account_groups as children.  Those account_groups can also have other children.  Each of these child account_groups have a different number of accounts assigned to them, but the inheritance structure allows any of the accounts in any of these child_groups to automatically inherit whatever permission the top level 'Administrators' account_group is granted.

* **Nodes & NodeGroups**

Nodes and NodeGroups will inherit permissions (what user account or account_groups are allowed to create/edit/or modify) from PARENT NodeGroups.  For example, node_group 'unix servers' has permissions which allow user account 'jsmith' to make updates to it.  'unix servers' node_group has nodes 'server1' and 'server2' assigned to it.  This means 'server1' and 'server2' will allow user 'jsmith' to update or modify them, because they inherited this permission from the 'unix servers' node_group.   Now, let's say 'unix_servers' has a parent node_group named 'all_systems' with the permission to allow user account 'mjane' to destroy it.  This means 'unix_servers', as well as 'server1' and 'server2' all will allow user account 'mjane' to destroy them because they've inherited this permission from their parent node_group.
