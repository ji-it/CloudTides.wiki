# Prerequisites
In order to try out the vSphere RESTful API, make sure the following are available:
* Accessible vSphere from local machine
* Access to vSphere account with elevated privileges for deploying and destroying VMs
* Postman API Client. Download [here](https://www.getpostman.com/downloads/)

## Setting up Postman Client
1. Install Postman for local OS based by following instructions on official [Postman Site](https://www.getpostman.com/)
2. Sign in with an account or skip the sign in to use the app.
3. Create an environment by clicking the eye icon and then "Add". Set up as the environment as shown below.

![Step 1: Creating an environment](https://github.com/dzl84/CloudTides/blob/master/doc/create_env_postman_1.png)

4. Set up the environment name and the variable: initial value pairs as shown in the image.
     * Environment Name - Use any name suitable for you. eg. vCenter
     #### Keys
     * vc: _ipaddress of vcenter_
     * user: _vCenter SSO login username_
     * password: _vCenter SSO login password_

![Step 2: Creating an environment](https://github.com/dzl84/CloudTides/blob/master/doc/create_env_postman_2.png)

5. Add the environment and select it at the _No environment_ option on Postman

![Step 3: Creating an environment](https://github.com/dzl84/CloudTides/blob/master/doc/create_env_postman_3.png)

6. Download the collection attached [here](https://github.com/dzl84/CloudTides/blob/master/doc/vSphere%20REST%20use%20cases.postman_collection.json) and import into Postman using the `Import` button and dragging the `.json` file.

# Before Use
1. Expand the resources for Deploy VM, or Destroy VM

2. Make sure the login request is sent to the following endpoint `https://{{vc}}/rest/com/vmware/cis/session` using `Basic Auth` type of authorization. Fill in the username and password as shown in the image below.

3. Click on Update Request button

4. Perform the actions using [RESTful API Test Cases](http://htmlpreview.github.io/?https://github.com/dzl84/CloudTides/blob/master/doc/index.html)

# Additional vSphere API References
[vSphere API Reference](https://code.vmware.com/apis/366/vsphere-automation/VMware-vSphere-Automation-SDK-REST-6.7.0/docs/apidocs/)