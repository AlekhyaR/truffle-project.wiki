To avoid unnecessary errors, Make sure you install 
- node version -> 12.x
- npm -> 6.14.x

### Install truffle using npm 
> npm install -g truffle@5.1.18 

Unbox react using truffle
> truffle unbox react
  
Note: Ignore warnings when you run the above command 

- In order to make sure react is installed successfully, react should start running at 3000 port in the localhost without errors.
> npm run start 

If you get an error message like 'react-scripts' is not recognized as an internal or external command," read ahead:

In the package.json, change the "react-scripts" version to "react-scripts": "3.4.1". 

> Run npm install

> Run npm install web3

Create a directory in the src directory called "contracts", and create file SimpleStorage.sol and copy the code from the original file and paste it in here. This is because create-react-app will only import from the src directory.In App.js, change the import of SimpleStorageContract to "./contracts/SimpleStorage.sol"

> Run npm run start

If this doesn't help, try to remove the client/node_modules folder and re-install the dependencies with 

> cd client && npm install

Refer this link for more solutions: https://www.udemy.com/course/blockchain-developer/learn/lecture/18342480#content

 