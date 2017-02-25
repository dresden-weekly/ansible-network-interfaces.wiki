This example shows how to bridge two network adapters.

### Ensure bridging utils are installed:
```yaml
apt: 
- pkg: bridge-utils
  state: present
```

### Configure your network like this

```yaml
network_interfaces:
- device: eth0
  description: bridge 1, NIC A
  method: manual

- device: eth1
  description: bridge 1, NIC B
  method: manual

- device: br0
  description: bridge 1
  bridge:
      ports: "eth0 eth1"
```

### This should result in something like this

```
iface eth0 inet manual
iface eth1 inet manual

iface br0 inet dhcp
  bridge_ports eth0 eth1
```