_By Bastien Patureau and Jiale Wu_

# Initialization

We logged in as stu17 to https://hyp-01.lab.ephec-ti.be/. Currently, we only have access to this address while we are connected on the school's network. We changed the password as demanded.

We logged in to the jumpserver using RDP with our matricule as our username and each of us changed our password.

# PFSense installation
Through the Proxmox interface, we turn on fwns1701 from the hyp-04 node.

The WAN interface is configure with these settings while the LAN interface stays untouched. : 

<img width="1189" height="661" alt="Capture d’écran du 2026-10-01 08-47-22" src="https://github.com/user-attachments/assets/6189b640-c198-4a78-a8b6-ae71ed479a01" />

We assigned the interface stuWan to WAN, stuMgm to LAN and OPT1 to the last one.

<img width="723" height="384" alt="Capture d’écran du 2026-10-07 14-30-37" src="https://github.com/user-attachments/assets/4929ae6d-3827-4d47-b4a2-df1dfd0d1071" />

After the initialization of PFsense, the rest of the configuration is in the GUI of PFsense now that we have access to it via the jumpserver at 172.31.80.217.

<img width="805" height="602" alt="Capture d’écran du 2026-10-01 09-10-42" src="https://github.com/user-attachments/assets/829d234e-e17b-4567-a7d7-a83c66664108" />

The first steps was to change the names of our interfaces in the name of clarity. We changed LAN to MGM and OPT1 to VMNet.
We then created a VLAN for our group which is the VLAN170 and attached it to VMNet. The two last steps were to make a rule to allow anything to pass the firewall for now and allow DHCP to function uin our vlan to give IPs to our VMs.

# Proxmox

For this part, we go back to https://hyp-01.lab.ephec-ti.be/ in order to start hyps1701 and initialize Proxmox. Here are the configurations we did : 

<img width="715" height="460" alt="Capture d’écran du 2026-10-05 11-39-45" src="https://github.com/user-attachments/assets/37df43db-49f9-4732-8958-3183b51033a8" />

the FQDN of this VM is hyps1701.lab.ephec-ti.be. We now can log in the VM with the jumpserver at 172.31.80.17:8006.

Once logged in, we can create a new linux bridge called vmnets to connect our VMs to our VLAN170 and stuVMNet. We then create a ZFS volume in RAID 1 (mirror) with the two available disks, then download the iso for our VM in https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/debian-13.7.0-amd64-netinst.iso.

Lastly, we deploy our first MV, deb-01 using the acquired iso. After making sure the new MV has access to the internet, the lab is over.

<img width="1187" height="665" alt="Capture d’écran du 2026-10-07 15-06-07" src="https://github.com/user-attachments/assets/e5928663-e42f-4c91-a54e-ed9c8e04691c" />
