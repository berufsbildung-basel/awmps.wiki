This Documentation should help to replicate a 1 on 1 dopy of the servers

**NUC Server**

# **Debian Installation**

1. select language: English
![IMG_4863](https://github.com/berufsbildung-basel/awmps/assets/132879006/ee3b010e-ac87-4bf4-ac1a-20c222667de0)

2. Select location to Switzerland

3. Configure Locales: United States

4. Configure the keyboard: Swiss German

5.Configure the network: enp86s0
![IMG_4864](https://github.com/berufsbildung-basel/awmps/assets/132879006/232898b3-8ebb-41ec-bdcb-9114124fc735)

6. Hostname: 
![IMG_4865](https://github.com/berufsbildung-basel/awmps/assets/132879006/fbe07558-91f8-4b94-8e1b-7188b29c846d)
amps

7. Leave Domain name empty

8. Root password: 1234
![IMG_4866](https://github.com/berufsbildung-basel/awmps/assets/132879006/25213179-cdaf-42e7-97c8-afeb54d534e6)

9. Skip Full name for the new user

10. Username for your account: ops

11. Choose a password for the new user: changeme
![IMG_4867](https://github.com/berufsbildung-basel/awmps/assets/132879006/cb022b45-9f3d-4bee-b98e-33ebb67e2764)

11. Partition disks: Guided - use entire disk
![IMG_4868](https://github.com/berufsbildung-basel/awmps/assets/132879006/e860c3d9-c511-43ab-8ef3-df90afb86f7a)

    1. SCSI3
![IMG_4869](https://github.com/berufsbildung-basel/awmps/assets/132879006/822d531b-08ab-490c-b32a-0446e4bb5543)

    2. All files in one partition
![IMG_4870](https://github.com/berufsbildung-basel/awmps/assets/132879006/75e6f992-f863-4b35-b49c-fadc67935317)

    3. Finish partitioning and write change to disk
    4. Write the changes to disk? ——> yes

# **Adding Users to sudoers:**

# **Postgresql**
### Installation:
1. “sudo apt update”
2. sudo apt install postgresql postgresql-contrib 
3. Press Y if it asks for confirmation

# **InfluxDB**
### Installation:
1. "sudo apt update"
2. Install InfluxDB: “ sudo apt-get update && sudo apt-get install influxdb “
3. To start InfluxDB: “ sudo service influxdb start

# **NodeJS**
### Installation:
1. “ sudo apt update” 
2. “ sudo apt upgrade”
3. “ sudo apt install nodejs ”
4. “ node -v” to make sure its installed

# **Nginx**
### Installation:
1. “ sudo apt update ”
2. “ sudo apt install nginx ”

# **desable root login from ssh**
1. Open the SSH configuration file: “ sudo nano /etc/ssh/sshd_config ”
2. Search for “PermitRootLogin yes” and change “yes” to “no”
3. Save and exit “ :wq “

