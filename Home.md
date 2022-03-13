# Welcome to TapWallet!
You can find "How to" guides on the right of this page

## What is this project about
Tapwallet is a taproot dedicated wallet which support scriptpath. I started this project because I was searching for wallets that support scriptpath, but only found keypath wallets. If you know a wallet with scriptpath features, please let me know.
This wallet should be seen as an experiment. The use case is to show how taproot could work. If other big wallets implement taproot scriptpath, I recommend you use them.

## Why this project could be interesting for you
* You are interested in taproot and want to know how a taproot wallet with scriptpath features could look like.
* You want to test around with scriptpath features. You want to create a taproot address with conditions like "My main key can always spend the bitcoin, my backupkey can spend after 2 years, my backupkey and my wife (multisig) can spend anytime."
* You would like to share your opinion in how a taproot wallet could look like. Either you are a user and just want to give your opinion or you are a developer and would like to contribute by finding bugs or writing your own code.
* You are a wallet developer and want to implement taproot but you don't know how scriptpath could look like. If you like the concept or want to lookup any code, you are free to use whatever you want. Writing a brand new wallet is difficult and time consuming. If better wallets like electrum or bluewallet implement scriptpath, I will be more than happy and you should probably use them.

## Warning
This project is in the alpha stage. It is still under development and should only be used on testnet. I found a critical bug (https://github.com/Donno1994/TapWallet/issues/10) which makes the wallet unsafe, that I need to fix.