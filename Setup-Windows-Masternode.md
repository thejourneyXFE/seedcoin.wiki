# How to install a Masternode for Windows 

One wallet is installed remotely on the VPS, it will not have funds in it for security reasons. It is called "cold wallet". One wallet is installed locally on your windows computer, it will have the funds in it. It is called "hot wallet". It proofs that you own the funds and is used as a remote control for your masternode. This guide covers installing an Seedcoin Masternode on a Windows system with a dedicated IP (maybe a Windows VPS) with a Windows wallet as controller.

### 1. Prepare Collateral

Open your Windows (hot) wallet, go to File > Receiving addresses. 
Label your main adress with something like "main.
Go to "New Address" to generate a additional new address.
Enter Label: MN1 (or MN2, MN3 ... if you have already some masternode running) for the new address.
Copy the newly made address with right click > copy address. 
Send exactly 50000 coins to the new address you just made and wait for at least 15 confirmations!
While you are waiting you can continue to the next step.

### 2. Prepare Masternode data

Open a new text document. Go to your controller (hot) wallet and go to Tools > Debug Console and:
- enter "masternode genkey" and copy the shown up private key to your text file. 
- enter "masternode outputs" and copy hown up the transaction id and the output index to your text file.
- copy your main wallet adress to the text file. 

### 3. Setup Masternode

Go to the masternode tab, click at "My Master Nodes" and at the "Create..." button.
Enter as Alias a short alias for your new node, for example "mn1". 
Enter in Address your VPS (cold) wallet static ip and the port 9999 like 123.56.23.56:9999. 
Enter in Privkey your private key you generated in step 2. 
Enter in TxHash your transaction id you copied in step 2. 
Enter in Output Index the number you copied in step 2. 
Enter in Reward Address your main wallet address . 
Enter in Reward % the number 100 ... to get 100% of the mn rewards to your main address.
Double check if everything is correct and hit the "OK" button.
Your masternodes shows up now in the "My Masternodes List. If not, hit the "Update" button ...
but do not start it now because we are not ready yet.

### 4. Set up your masternode

Go to your windows machine or windows vps. Install and open the Seedcoin wallet and let it sync the blockchain.
Balance will show 0 TLM because it generated a new wallet file for you. Close the wallet now.
Go to windows search and enter firewall. Open port 9999 for outgoing and incoming transactions.
In windows click "Start" or go to the windows search and type type %appdata% and select the Roaming file.
Your appdata/romaning folder should open now in explorer. Enter the directory Seedcoin and modify the file Seedcoin.conf
If you dont have a Seedcoin.conf file, rightclick and select New > Textdocument. 
Copy the following lines into your newly created text file and fill in your IP and masternode key from step 2:

    port=9999
    server=1
    listen=1
    logtimestamps=1 
    maxconnections=256
    masternode=1
    masternodeaddr=123.56.23.56:9999
    masternodeprivkey=your_private_masternode_key_here

Save the textfile. On top of the explorer go to "View" and put a check to "File Extensions"
Rename the file to Seedcoin.conf - be sure that its not called to Seedcoin.conf.txt
Start your wallet now.

### 5. Start your masternode

Go to your controller (hot) wallet, if its locked unlock it first. Select your masternode and hit the start button.
Do not stake with your controller wallet because you will mess up the collateral. Leave it locked or put staking=0 in 
the Seedcoin.conf file of your controller wallet. Your newly activated masternode should show up in the list quickly
and you will receive your first rewards in a while.