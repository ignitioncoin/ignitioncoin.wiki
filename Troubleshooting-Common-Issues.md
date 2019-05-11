# Troubleshooting of Common Issues

## Won't/Can't Sync? Stuck in the Middle of Syncing?
Sometimes, the chain has trouble syncing in the wallet. There are several reasons this could be, but most commonly, it is because your node cannot find peers, or can't find enough peers. To remedy this, you should add known peers to your Ignition.Conf file. 

### On Windows:
Start by opening the Ignition data directory folder, by typing %APPDATA%/Ignition in windows explorer bar like so,

![This is how your windows explorer bar should look](https://ignitioncoin.org/images/appdata-example.png)

then, right click on Ignition.conf, and click `Open with..` option and select Notepad

Then go to Chainz Explorer page (other explorer websites have their own form of this, so you can use those as well), and click "nodes list" button next to the latest version number: https://chainz.cryptoid.info/ic/#!network

![](https://ignitioncoin.org/images/chainz-node-list-1.png)

Then from the node list page, copy and paste all or some of the lines from there, (I'd suggest at least 5 or 10), and paste the lines into the Ignition.conf file (in notepad), and then save and close the conf file.

![](https://ignitioncoin.org/images/chainz-node-list-2.png)

Then finally, exit the wallet with File-> Exit in the wallet. Then start it back up and it will try to connect to these peers to get new peers