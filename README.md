# Talos FRR Extension

This extension provides [FRR (FRRouting)](https://frrouting.org/) as a Talos extension service, enabling a full routing suite directly on your Talos nodes.

## Installation

Add the extension to your `machine.install.extensions` list in the Talos machine configuration:

```yaml
machine:
  install:
    extensions:
      - image: ghcr.io/containdk/talos-frr-extension:<version>
```

## Configuration

The extension is configured using the `ExtensionServiceConfig` resource. This allows you to define the necessary FRR configuration files.

The following is a simplified example of how to configure BGP:

```yaml
apiVersion: v1alpha1
kind: ExtensionServiceConfig
name: frr
configFiles:
    - content: |
        zebra=yes
        bgpd=yes
        staticd=yes
      mountPath: /etc/frr/daemons
    - content: |
        !
      mountPath: /etc/frr/vtysh.conf
    - content: |
        frr defaults datacenter
        hostname talos-node
        log stdout
        !
        router bgp 65000
          bgp router-id 192.168.1.10
          neighbor 192.168.1.1 remote-as 65001
          neighbor 192.168.1.1 description Upstream Router
          !
          address-family ipv4 unicast
            neighbor 192.168.1.1 activate
            redistribute connected
          exit-address-family
        !
        line vty
        !
      mountPath: /etc/frr/frr.conf
```

## Health gate

The extension can stop announcing an address while a local service is unhealthy.
Mount `/etc/frr/healthgate.conf` to turn it on; without the file the gate does nothing.

```yaml
  - mountPath: /etc/frr/healthgate.conf
    content: |
      GATE_URL=https://127.0.0.1:6443/livez
      GATE_PREFIX_LIST=PL_APIVIP
      GATE_SEQ=5
      GATE_PREFIX=192.168.20.10/32
```

The gate checks `GATE_URL` every `GATE_INTERVAL` seconds (default 2) with a `GATE_TIMEOUT` of 2 seconds.
After `GATE_FAIL_COUNT` failed checks in a row (default 3) it sets `ip prefix-list GATE_PREFIX_LIST seq GATE_SEQ` to `deny GATE_PREFIX`, and after `GATE_OK_COUNT` successes in a row (default 5) back to `permit`.
`frr.conf` has to define that entry as `permit` and use the prefix-list where the address is announced, for example in the route-map on `redistribute connected`.

The gate arms on its first successful check, so a node whose service has never answered, such as a control plane during bootstrap, keeps announcing.
It writes to the running configuration only; a restart of FRR starts from `frr.conf` again.

## Troubleshooting

You can check the status and logs of the FRR service using `talosctl`:

```bash
talosctl service frr status
talosctl logs frr
```

To interact with FRR using `vtysh`, you can use `talosctl` to execute commands if necessary, though most interaction is done via providing configuration through the `ExtensionServiceConfig` resource.
