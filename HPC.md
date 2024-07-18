## HPC Account Creation and Troubleshooting

### Instructions for Requesting a New HPC Account

* Go to The Spot (https://thespot.mskcc.org/esc/) and open a new ticket under: "Services by Department > IT > Research Applications and Services > High Performance Computing (HPC) > HPC Account Change Request"
   * Request type is "New Account"
   * Cost center is 50661 for Chan Lab
   * Lab Admin is Christina Marciante
   * Save your ticket id (something like RITM0305932) for later
* If you have not already done so, request a MSKCC Slack account through The Spot under: "Services by Department > IT > Research * Applications and Services > Research Computing > Request to Create a Box, Slack or GSUITE account."
  * This is processed automatically, typically within a few minutes.
* On the MSKCC Slack, Message Alejandro Krauskopf and message your HPC Account Change Request ticket id to expedite approval
* If you do not have an MSK e-mail address or access to VPN, contact Christina, who can set you up with work-around access to HPC.

### HPC Debugging and Troubleshooting
The following channels exist on the MSKCC Slack workspace to deal with issues relating to HPC services and are the fastest modes of communication with the HPC team:

* hpc_mskcc: Support for all things HPC.
* hpc-ondemand: Support for any On Demand service provided by HPC (e.g. Lilac On Demand).

## IRIS
### SSH
Enter the following in your command line interface:
```bash
ssh <MSKusername>@islogin01.mskcc.org
```
When prompted, enter your MSK password to log in to the cluster.

### Storage
* Home Directory: Located at `/home/$USER`, this directory has a limit of 100GB.
* Compute Storage: Located at `/data1/chanj3`, the current quota for the lab is set at 20TB.
* Software Storage: Located at `/usersoftware/chanj3`, your lab has 100GB space allocated.
* Scratch Space: Located at `/scratch/chanj3`, your lab has 1TB of Flash storage allocated.

### Data transfer 
This is the data transfer node which you can utilize for copying and transferring files: `isxfer01.mskcc.org`

### Open OnDemand
For any applications that need a graphical interface, we highly recommend using our web-based tool Open OnDemand via this link: https://isvood001.mskcc.org/pun/sys/dashboard; this allows users to launch different applications within an interactive job on the cluster. 

### User Documentation
For more detailed information about using the cluster, please feel free to refer to the user documentation attached [here](https://github.mskcc.org/pages/HPC/userdocs/)
