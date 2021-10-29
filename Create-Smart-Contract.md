* In Visual studio code, navigate to BlockChainWorkshop Folder 
* Open the terminal by pressing CTRL + ~ .
* Run the following command `truffle init` to initialize the truffle project to create solidity program files for development.
* Create a new file called 'HelloBlockchain.sol' in the contracts folder.
* Copy the code from the [gist file here](https://gist.github.com/karthikeyanVK/bcce231e7d8659342139afaa2b1b2618) to the 'HelloBlockchain.sol'
* Create a new file called '2_deploy_contracts.js' in the migrations folder.
* Copy the code from the [gist file here](https://gist.github.com/karthikeyanVK/0467de33a8c9208c965b4d60d76da243) to the '2_deploy_contracts.js'
* Navigate to truffle-config.js and copy the content and replace(delete all other contents) from the [gist file here](https://gist.github.com/karthikeyanVK/e951c5d4077772ea480660b1eecff2de)
* Right Click on 'HelloBlockchain.sol' file and select 'Build Contracts'
* To see the build logs, Click on the Output tab and select the 'Azure BlockChain' as shown in the following screenshot
  ![](https://github.com/karthikeyanVK/BlockChain-101/blob/main/images/buildoutput.png)

* Right Click on 'HelloBlockchain.sol' file and select 'Deploy Contracts', you will be prompted with the network, select development.
* If all works well, you should see the following message.
![](https://github.com/karthikeyanVK/BlockChain-101/blob/main/images/deploysuccess.png)