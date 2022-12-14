Welcome to TapWallet!

This project is in the alpha stage. It is still under development and should only be used on testnet.

# Current features of the wallet
*  Create private - public key pairs:
> It is possible to create key pairs by entering a private key or an entropy. If the public key has an odd y-coordinate, the key pair will be negated to conform to BIP340. You can enter public keys of other people.
*  Create MultiSig keys:
> You can combine several public keys into one aggregate multisig key. The public keys are tweaked before, to prevent the key-cancellation-attack. To sign with this multisig key, a valid signature of all participants is needed.
*  Create a script from each key:
> For the scriptpath spend, you can create a script of each public key. At the moment you can create simple signature-only scripts, timelock scripts or hashlock scripts.
*  Create a taproot address from one keypath key and the scripts:
> You can choose freely which scripts you want to hash in which order until one merkle hash is shown. You can now select that merkle hash and one key of your choice (the key you probably most often use) to create a taproot address with the corresponding keypath and scriptpath.
*  Spend via singlesig or multisig:
> Depending on how many keys are part of the address/script, the wallet creates a multisig or a singlesig transaction.
If you do multisig and don't have all keys yourself, you need 3 rounds of communication with your parnters (MuSig1). The wallet does not use CheckSigAdd, so threshold signatures (m of n) are not possible yet.
*  Spend via keypath or scriptpath:
>  The keypath is the normal way to spend the bitcoin (and the only one that most other taproot wallets support). Your transaction will look like any other taproot transaction with all scripts hidden from the blockchain.
However, **you can choose to spend by fulfilling any of your scripts** (as kind of a backup). The transaction will be a bit bigger and you unveil, that you are spending with a script. Apart from the used script, all other scripts will not be unveiled. The scriptpath is what makes this wallet different from other wallets.
*  BIP39 and BIP32 (Mnemonic seeds)
>  You are able to enter a seed or xpub instead of a single private or public key. You can import as many as you want and combine them in any way (Create your own seed for keypath spend. Import your son's xpub and put a 4 year timelock on a script if you pass away).
*  Use several addresses (related to BIP32)
>  Your wallet will create many taproot addresses for you by using different keys of your xpubs. (This partly fixes address-reuse that is currently happening.)
*  Spend to many addresses:
> You can send to as many addresses as you want.

# Features I'm working on now
* Make the whole wallet more user friendly.
* Show details of past transactions.

# Features I will add in the future (see my feature requests under the "Issues" tab)
* Look in the "issues" folder under https://github.com/Donno1994/TapWallet/issues