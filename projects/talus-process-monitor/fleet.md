# Talus — Fleet

Scaling Talus from one host to many machines, and how licenses seat-count.

## One key per machine

Talus is licensed per machine, per year:

- **Single** — one host, $50 / year.
- **Fleet** — $30 / machine / year, minimum 10 machines (i.e. a $300 minimum
  order for 10 seats).

A license key is bound to a fingerprint of hostname, CPU model, MAC addresses
and `/etc/machine-id`. Cloned VMs that share a fingerprint will collide — run
`deactivate` on the source before re-imaging.

## Installing across a fleet

Use any configuration management. The license activation is idempotent and
offline-tolerant (30-day grace, then a re-activation ping).

```bash
# Ansible-shaped example
- name: install + activate Talus
  hosts: all
  tasks:
    - name: install binary
      ansible.builtin.command: talus install
    - name: activate license
      ansible.builtin.shell: talus license activate {{ talus_license_key }}
      register: act
      ignore_errors: true
```

## License server failover

The binary tries the primary activation server first, then a comma-separated
failover list, transparently:

```bash
export TALUS_LICENSE_SERVER=https://lic.hartwell-labs.pl
export TALUS_LICENSE_SERVER_FAILOVER=https://failover.hartwell-labs.pl,https://backup.hartwell-labs.pl
```

Set `TALUS_LICENSE_SERVER_FAILOVER=""` to disable failover. Both servers share
the same backing storage, so seats and revocations are identical everywhere.

## Moving a machine

1. On the old host: `talus license deactivate`
2. On the new host: `talus license activate <KEY>`

If you cannot reach the old host (decommissioned, crashed), open a ticket with
your order number and the license key; an operator will free the seat.

## Centralized monitoring

Fleet Enterprise ships `talus monitor --json` and a gRPC/REST control plane.
For a live fleet dashboard, point each node's `--web` at a central relay via
`TALUS_WEB_AUTH=1`.

See also: [Quickstart](quickstart.md) · [Configuration](configuration.md) · [License API](api.md).

[← Talus Process Monitor overview](https://hartwell-labs.pl/talus-process-monitor/)
· Documentation: [https://wiki.hartwell-labs.pl/projects/talus-process-monitor/](https://wiki.hartwell-labs.pl/projects/talus-process-monitor/)
