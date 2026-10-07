# Initialization

We logged in as stu17 to https://hyp-01.lab.ephec-ti.be/. Currently, we only have access to this address while we are connected on the school's network. We changed the password as demanded.

We logged in to the jumpserver using RDP with our matricule as our username and each of us changed our password.

# PFSense installation
Through the Proxmox interface, we turn on fwns1701 from the hyp-04 node.

The WAN interface is configure with these settings : 
<img width="1189" height="661" alt="Capture d’écran du 2026-10-01 08-47-22" src="https://github.com/user-attachments/assets/6189b640-c198-4a78-a8b6-ae71ed479a01" />
<img width="723" height="384" alt="Capture d’écran du 2026-10-07 14-30-37" src="https://github.com/user-attachments/assets/4929ae6d-3827-4d47-b4a2-df1dfd0d1071" />
The LAN interface stays untouched.
After the initialization of PFsense, the rest of the configuration is in the GUI of PFsense.