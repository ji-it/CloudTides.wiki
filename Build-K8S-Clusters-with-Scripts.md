> Note that in order to successfully finish the following steps, you have to first: 
> 1. Generate a RSA-key pair on your own client machine and revise the authorized_key file under the /root/.ssh directory to add your public key (for root-login). 
> 2. Clone the whole CloudTides repository on your client machine. 
> 3. Execute `git clone https://github.com/vmware/pyvmomi-community-samples` and copy the `tools` folder under `Tools` in our `PyVmomi` package. 

1. Use the template named `kube-scripts-updated` to deploy two VMs (1 for master node, 1 for worker node). The 3 scripts (kube-master-script, kube-worker-script and kube-worker-script-delete) are pre-stored within it. Get the IP address of these VMs. 
2. On the client machine, `cd` to the directory of the file `execute_program.py`. 
3. For the master node, use `python execute_program.py -s (the address of vCenter, 202.121.180.3) -u (username) -p (password) -i (address of VM) -r (username of VM) -w (password of VM) -l /home/ve450/kube-master-script -f "/etc/network/interfaces > /tmp/plop"` on the client machine. 
4. The script executed on the master node will generate a file named `add.txt`. It will be useful for worker nodes to join the cluster. 
5. Using `scp`, send the `add.txt` file to the home directory of the VM which will be used as a worker. 
6. On the client machine, use `python execute_program.py -s (the address of vCenter, 202.121.180.3) -u (username) -p (password) -i (address of VM) -r (username of VM) -w (password of VM) -l /home/ve450/kube-worker-script -f "/etc/network/interfaces > /tmp/plop"`. 
7. The script will make use of `add.txt` and get the key to join the cluster. Then it will join the cluster. 