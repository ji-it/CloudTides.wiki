# Installing
To install the tools, download with the command
> 
`git clone https://github.com/vmware/pyvmomi-community-samples`
> 
Then, after the tool is installed we can run a program in python to execute some simple scripts in the VM.
# Executing a Program
>
In the test, the ls command is used. And the script, or program of this command is in /bin. 
***
>
By running the code that [executes program in vm](https://github.com/dzl84/CloudTides/blob/master/Tools/execute_program.py)
the configuration is as follows:
>
>`-s (the address of database) -u (username) -p (password) -i (address of VM) -r (username of VM) -w (password of VM) -l (the script to run,with path) -f "(other arguments）"`
>
After running the program，the python program will output a success/failure message. And we can find the output in the VM.

