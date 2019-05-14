## This Guide is to help using the Setup Manager Script located in the scripts folder of the repository.

### If you have reached this page after using the setup script, skip to step 5


**The Setup Manager script can assist you in compiling, installing, and backing up Ignition nodes, as well as setting up a masternode (hot/cold masternode). This script works on Linux by running the script: setup-manager.sh **

When text looks like: `this` - it means it is code/commands to execute in the terminal of your machine/vps.

***

1. Clone the Github repository of Ignition Coin or download the setup-manager.sh script manually to your linux machine (Note: this script is only meant to be run on Ubuntu 16, but may work on other linux machines (not tested!!))

   To clone the repository, install git by running `sudo apt-get install git`

   Once git is installed, you may clone the repository, by running 

        git clone https://github.com/ignitioncoin/ignitioncoin

   ---

   If you would rather download the script directly, run 

   `wget https://raw.githubusercontent.com/ignitioncoin/ignitioncoin/master/scripts/masternode-setup.sh`

2. The repository is accessible within the folder you used the git command in, enter the scripts folder by doing `cd ignitioncoin/scripts`

   If you opted to download the script directly, you can skip this step

3. Now, to run the setup manager, type `chmod +x setup-manager.sh && ./setup-manager.sh`

4. Choose one of the available options by entering the corresponding option's number, and hit enter.

5. If you chose to setup a master node, for maximum security we strongly recommend running a controller (cold) wallet on a separate machine. We will only give official support for this method as it is the most secure method. Skip to the end of this guide on instructions for setting up a windows cold wallet for master node use.

6. If you chose to setup a master node, the setup manager will install or compile and install Ignition software. At the end of the install process, it will ask you to input your masternode genkey. This key is generated in the Controller (Cold) Wallet, just paste it into the terminal and press Enter.

7. After inputting your master node's genkey, your linux machine is all set. The node will begin to sync after the install process completes, and the installer will give you some basic information about your node, including your IP, the PORT the node is running on, and some basic commands to utilize for monitoring.



## Windows Controller Wallet Setup

1. Open your controller/cold wallet and click on `RECEIVE` tab.

2. Click on `NEW ADDRESS` at the bottom and name it something representative of it being your masternode address, like MN1

3. Copy the new address, and then click the `SEND` tab, paste the address into the address bar, enter 3000 exactly into the amount, and click the `SEND` button. This will create a proper, valid master node transaction to enable your master node in your controller/cold wallet.

4. After you send, ensure you lock your wallet, or use coin control to lock the 3000 IC input specifically, so it does not begin staking, which will invalidate the master node transaction (requiring you do the controller wallet steps again from the start) if it does earn a stake.

5. Now we need to acquire masternode key and txID that identify your collateral. These to pair your local wallet with remote wallet (VPS) beside the VPS IP and masternode port.

    At the top of wallet click on Help -> Debug Window.
    
    Type `masternode genkey`
    
    You will be given a random alphanumeric characters. Copy it and paste into temporary text file. Example: 5dTjd1QpbisUWgtQhXAQbGDJBi6qDew1ask3lkfnvjdjH3h
    
    Type `masternode outputs`
    
    You will be given the txID so long as the earlier 3000IC transaction has at least 1 confirmation, with an extra number which is usually 0 or 1 called the index. Copy it and paste into the temporary text file. Example: 45e5fb9086ded1efbd5523aa25fe08ebb23yh67c7283e78d87b3bf4f2bd29dbd 1

6. Now click on the `MASTERNODES` tab then `CREATE`. This will open a window with input boxes, fill them in:

    ALIAS= the name of your master node, maybe MN1, or whatever name you'd like to give this master node

    ADDRESS= your VPS IP and for port has to be 44144. Example: 2.3.4.5:44144

    PRIVKEY= the result from masternode genkey

    TXHASH= the 1st part of masternode outputs

    OUTPUTINDEX= the 2nd part of masternode outputs

7. Click OK. Restart wallet. This will create a file masternode.conf in your app data folder (press Win Logo + R then enter %appdata%) with with pattern below:

    `vpsIP:MNport privkey TxHash index`

8. Now go to the `MASTERNODES` tab again, if nothing appears, hit the `REFRESH` button, and then click `START` or `START ALL` button. If it says Not Capable, don't worry, in a hot-cold master node setup, only what is on the linux/hot machine is accurate, as that is the actual master node.

9. Your all set now. You can check that your masternode is running by typing `ignitiond masternode status` in the linux machine's terminal 