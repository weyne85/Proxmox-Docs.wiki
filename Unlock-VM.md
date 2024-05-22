##### First try:

```bash
qm unlock <VMID>
```

##### If it fails:

```bash
ps aux | grep "/usr/bin/kvm -id <VMID>"
```

Search for the Proccess-ID and than type:

```bash
kill -9 process_id
```