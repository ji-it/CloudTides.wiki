> Note: Skip SSL verification is necessary to connect to the vCenter. Be sure to include **--no-ssl** argument when running the scripts.

## Install pyVmomi

```
$ pip install pyvmomi
```

## Query CPU/memory/disk utilization of ESXi host

[Query utilization](https://github.com/dzl84/CloudTides/blob/master/pyVmomi/query_usage.py)

## Deploy VM from template / Destroy VM

[Deploy](https://github.com/dzl84/CloudTides/blob/master/pyVmomi/clone_vm.py)

[Destroy](https://github.com/dzl84/CloudTides/blob/master/pyVmomi/destroy_vm.py)

## Suspend / resume VM

[Suspend and resume](https://github.com/dzl84/CloudTides/blob/master/pyVmomi/suspend_resume_vm.py)