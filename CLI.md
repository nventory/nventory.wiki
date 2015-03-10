The CLI comes in two flavors:  perl and ruby.  The perl  and ruby version can be built into an RPM from the source code and distributed.   The ruby version of the CLI has also been distributed on rubygems.org as 'nventory-client' gem.  

You need to make sure you have /etc/nventory.conf or $HOME/.nventory.conf which defines:

```
server = http://mynventory.mydomain.com
```

## CLI basic examples

Fetch list of all nodes in the database:
```
nv --get
```

Fetch nodes with names containing 'dns'. Since searching by name is so common there's a shortcut for it.
```
nv --get name=dns
```

```
nv --name dns
```

Fetch the node with the name 'dns1.example.com':
```
nv --exactget name=dns1.example.com
```

Fetch nodes running some version of CentOS. Since some of these field names are long there are shortcuts (--getfieldnames will show you all field names and any shortcuts).
```
nv --get operating_system[name]=CentOS
```

```
nv --get os=CentOS
```

Fetch nodes which are HPs:
```
nv --get hardware_profile[manufacturer]=HP
```

```
nv --get hwmanuf=HP
```

Fetch nodes which are DL360s. The hardware profile information (manufacturer and model) are concatenated to form the hardware profile name, so you can generally search the name field for either piece of info, unless you want/need to make sure you only match one field or the other.
```
nv --get hardware_profile[model]=DL360
```

```
nv --get hardware_profile[name]=DL360
```

```
nv --get hwmodel=DL360
```

```
nv --get hw=DL360
```

Fetch nodes by MAC address:
```
nv --get network_interfaces[hardware_address]=BD:8B
```

```
nv --get mac=BD:8B
```

Multiple search terms are combined with AND by the server. This gets DL360s running CentOS:
```
nv --get hw=DL360 --get os=CentOS
```

Once you have some nodes you can perform operations on them.

For example, get all fields for each of the nodes in your query:
```
nv --get hw=DL360 --allfields
```

All fields except the network interface data and swap:
```
nv --get hw=DL360 --allfields network_interfaces,swap
```

Get only certain fields:
```
nv --get hw=DL360 --fields kernel_version,swap
```

Change things:
```
nv --name dns1 --set status=Active
```

```
nv --name dns1 --set 'rack[name]=Chicago B3'
```

You can query for things other than nodes.

VIPs with names containing 'xml':
```
nv --object vips --name xml
```
See the CLI help for some options specific to getting and updating node groups.

## CLI Advanced Examples

How to remove a name alias for a node
```
##### LIST THE NAME_ALIASES BELONG TO THE NODE ######
$ nv --exact name=mytestsnode1 --allfields |grep alias
name_aliases[created_at]: 2010-06-21T21:25:18+00:00
name_aliases[id]: 11456
name_aliases[name]: myalias
name_aliases[source_id]: 7360
name_aliases[source_type]: Node
name_aliases[updated_at]: 2010-06-21T21:25:18+00:00


##### RETRIEVE THE NAME_ALIAS OBJECT YOU WANT TO DELETE #####
$ nv --obj name_aliases --exact id=11456 
blahalias


##### DELETE THAT NAME_ALIAS OBJECT #####
$ nv --obj name_aliases --exact id=11456  --delete
** You have requested to delete node(s) **blahalias
This will delete 1 nodes.

Deleting blahalias, continue?  [y/N]: 
y


##### ENSURE THE NODE NO LONGER HAS THAT NAME_ALIAS #####
$ nv --exact name=mytestnode1 --allfields |grep alias
```

How to search for nodes AND list out the node_groups and tags they belong to
```
$ nv --get name=mytestnode --showtags
```

How to search for node_groups AND list out the tags they belong to
```
$ nv --objecttype node_groups --get name=mynode_group --showtags
```

How to create a new tag, and verify it was crated
```
$ nv --createtag mynewtag
$ nv --objecttype tags --exact name=mynewtag
```

How to add a new or pre-existing tag to a node_group
```
$ nv --addtagtonodegroup mynewtag2,app_server_node_group
```

How to remove a tag from a node_group
```
$ nv --removetagfromnodegroup mynewtag2,app_server_node_group
```
