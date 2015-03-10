# Node

Any physical or virtual unit of your systems environment (computers, network gear, storage devices, consoles, power distribution units, blade chassis, etc).

Nodes are the main objects in which all other objects revolve around, in relation.  For example, [[NetworkInterface]] objects relate to node objects directly.  Network ports relate to [[NetworkInterface]], which in turn relate to nodes.  Racks relate to nodes directly.  Datacenters relate to racks, which relate to nodes.  So on and so forth.

### Attributes

* name **(required)**
* [wiki:hardware_profile] **(required)**
* [wiki:status] **(required)**
* serial_number
* operating_system
* processor_count
* processor_manufacturer
* processor_model
* processor_core_count
* physical_memory
* physical_memory_sizes
* os_memory
* os_processor_count
* swap
* power_supply_count
* console_type
* uniqueid
* kernel_version
* description
* asset_tag
* timezone
* expiration
* contact
* virtualarch
* vmimg_size
* vmspace_used
* used_space
* avail_space
* os_virtual_processor_count
* config_mgmt_tag
