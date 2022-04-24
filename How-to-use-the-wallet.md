# Installation
1. Dowload this reposity: https://github.com/Donno1994/TapWallet
2. You need python installed. 
3. Open your command terminal (cmd), go to the folder of this project and open TapWallet.py with “python tapwallet.py”

# Wallet
The wallet is divided into several sections.
* There are three tabs at the top
* "Key creation tab" - Here you can create your keys that you will need to generate your taproot addresses
* "See addresses tab" - Here you can see a list of your generated addresses (after you have created your taproot addresses)
* "Create Transaction tab" - Here you will create your transaction

* The address container field on the bottom
* The console on the top right

## Create taproot address
the following steps will guide you through "creating a taproot address"

### Create one or more keys
In the key creation container you can create key pairs and attach a label to the keys:
Taproot requires your public key to have an even y-coordinate (BIP340). If it doesn't have one, the key pair will be negated.

* Create a random key pair
* Create a key pair from entropy. Your input will be hashed and used as a private key. This is nice to recreate keys quickly for testing purposes, but is dangerous and not recommended for mainnet.
* Enter your own private key.  Don't be surprised if your key changes after you enter it. The key was negated to have an even y-coordinate.
* Enter a x-only public key, if you don't have the corresponding private key. Your parnter **must** have created a valid BIP340 public with an even y-coordinate. If he used this wallet, it will aleady be a valid public key. Otherwise this wallet will "think" that it has an even y-coordinate and will produce wrong keys and scripts.
* After clicking "Add Key", the public key will be shown in the address container at the bottom. Public keys are always blue.

### Create multisig keys
* Hold the "control key", click on several public keys and release control. You will be asked what label to give to the multisig key.
* This is a m of m multisig key. All participants need to sign for a transaction. Although technically possible, you can't use a multisig key in another multisig setup in this wallet.

### Choose your keypath key
The taproot address will be calculated from one public key and one merkle root.
* Which public key should be used as your main key? This will form the keypath. Transactions from this key will look like a normal transaction and are cheap.
* You can also use a multisig key. Sending requires signatures from all keys, but the transactions will look like a single sig transaction.
* You don't need to do anything with the main key just yet. Just keep in mind that you will use it as a main key. If you want, you can still use that key in a multisig with other key and have it as a main key at the same time.

### Create scripts
A script defines under which conditions the btc can be spent. Every bitcoin address is basically a script. Usually it says "signature for public key xyz is required" but can also include hashlocks timelocks or other certain conditions.
With this wallet you can add an absolute (state a block height) or relative (state a block delay) timelock.
* Double click any public key (can also be a multisig key) and enter a label if desired
* Choose if you want to add a relative, absolute or no timelock.
* Click on "Create script"
* A script container will be shown in the bottom and linked to the public key. These are always red.
* A hash of the script is created and added in green. This is the "TapLeaf" and will be part of the merkle hash.

### Link scripts together and create a TapTree
You will now create a merkle tree of your script hashes which will be part of the taproot address. If you only have one script, then you already have the merkle root. If not, follow the next steps.
* Hold "control-key", click on exactly two hashes (First you only have the script hashes, just click on the script) and release control. A new hash will be created and shown.
* Continue hashing, until you have one final hash that was created from all scripts you want to include.
* Sth. to consider: When you use a script in a transaction, you publish the script and also the parnter hashes that are needed to create the child hashes.
The more hops your script is away from the merkle root, the more expensive the transaction will be. If a script is not probable to be used, you can have it further away, but keep probable scripts close to the merkle root.
### Combine keypath and scriptpath into the taproot address
You can now create different scripts to implement your own logic and connect them to a merkle hash. Together with your main key, you can create the taproot address.
1. Hold "control-key", click on your main key and on your merkle hash and release control.
2. A warning will be shown. If you agree, all keys, scripts, hashes which were not chosen to be included in the address (no link to the main key or merkle hash) will be removed, to make the display tidy. If we create a key, but don't use it in the address, we won't need it.
3. The taproot address will be shown in darker green. You can send money to it with wallets that enabled "Pay to taproot".

## Spend from address
Here you will learn how to spend funds from the address

### Difference keypath and scriptpath
* Keypath is the way how you most likely want to spend. You create a transaction (send 0.1 BTC to Bob), your wallets creates a signature from your main key and your merkle root (which is used as a private key), combines them and publishes normal transaction.
* The scriptpath can be seen as a backup path. If Alice looses her main key, she can have a script that says "Backup key can spend after 1 year. Backup key and Charlie (multisig) can spend anytime. Charlie alone can spend after 3 years." These are more unlikely to happen, but if Alice's main key is not available, there are backups.
* Scriptpath transactions will publish the signature, script, some hashes and the main key to the blockchain. They are bigger (more expensive) and less private (everyone can see that it was a script spent, that Alice's key was the main key and that there are probably more scripts (without knowing what they are).

### Building the transaction
Building the transaction is similar to other wallets. However, you will have to choose the available UTXOs on your own. The wallet will not do that for you. You have to enter the address and amount, create a custom fee according to current fee prices (1000 sats is always default) and check your change that you would get back.
* Click on the transaction tab
* Click on "Check balance" (maybe a couple of times) to get your balance as UTXOs
* Enter your transaction information (recipient address, amount, fee)

### Sign via keypath or scriptpath?
If you have access to the main key or are part of the multisig that makes the main key, you should consider signing via keypath. If you are part of the multisig, but not everybody wants to sign, or you are only part o a scriptpath script, then you have to choose scriptpath.
* On the "transactions tab" on the right you have a radio button where you can choose between keypath and scriptpath.
* Keypath just has the option to spend via the main key. If it is a multisig key, it is splitted into the different single keys. Click the checkbox for all keys that you want to sign (if you have the private key)
* Scriptpath will show you the different scripts and the corresponding keys. First choose the script you want to use, then choose the keys you want to sign with.
* Now you the "Create transaction" button should be available.

### Single Sig transactions
* If your keypath or scriptpath script just contains one key (and you own the private key), the wallet will create a signature. For keypath it will be smaller, for scriptpath a bit bigger.
* The signed transaction can be broadcasted, or copied to be published via a different wallet (electrum etc.)
* The wallet will not really show errors, if there are any. Check in electrum if you want to know what went wrong.
* The wallet does not check if any timelocks are met. If it is not met, the transaction will still be sent, but won't be accepted by the nodes.

### Difficulty of using multisig
* multisig with this wallet is a bit different to traditional multisig.
* Traditional multisig published all signatures to the blockchain (m of n is possible). Non interactive setup. Everyone just needs to provide a signaure
* This is also possible with taproot (OP_CHECKSIGADD), but not implemented in this wallet.
* This wallet takes the different signatures and merges them together into one. That's why it looks like a single sig transaction.
However, this means it can only do a m of m transaction and it is more interactive to prevent some known attacks. 3 rounds of communications are required. It is possible to reduce that to 2 rounds (MuSig2), but that's not implemented.

### Creating the multisig transaction
When you clicked "create transaction", when not selecting all keys that are necessary, a multisig window opens.
Your wallet now creates a nonce private - public key pair and a corresponding hash. The nonces are needed for the signature and everyone needs to create an own random nonce.

You will see all keys, that are part of the multisig. Your own keys have a 32*<selected_UTXO_number> Byte hash inside the field.
* (Communication round 1) Copy the hash inside the entry field and send them to your parnters.
* Everyone enters the hash that he received into the field of the corresponding parnter.
* (Communication round 2) On the next page your see the nonce public key. Send it to your partners.
* Everyone enters the nonce public key that he received into the field of the corresponding partner.
* (Communication round 3) Now your wallet creates his own signature. Share this with your partners.
* Everyone enters the signature that he received into the field of the corresponding partner.
* You can now create a valid signature and publish the transaction

