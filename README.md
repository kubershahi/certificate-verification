<p align="center">
  <img height=200px src="./client/src/images/logo.png" >         
</p>

<h1 align="center"> aCERT </h1>
<h3 align="center"> Blockchain based records for academic credentials </h3>

## About
aCERT issues and verifies blockchain-based records for academic credentials. The open standard ensures public and secure verifiability of digital records.

## About this repository
aCERT was a team course project for Blockchain & Cryptocurrencies at Ashoka University (2022). It was first hosted at [pseudoproof/certificate-verification](https://github.com/pseudoproof/certificate-verification); this fork is the maintained copy, because that account is no longer accessible.

**My contributions:** the backend, certificate hashing and the Solidity smart contracts; later, the move from the retired Ropsten testnet to Sepolia, wallet UI fixes and the deployment docs.

## Implementation Details
We used the MERN stack to build a fully functional website and on top of that, used Truffle, as the backend, to write and deploy smart contracts on the Sepolia testnet (originally Ropsten, which has since shut down) and Drizzle, as the frontend, to get the smart contract state as a Redux store and interact with it.

See the project presentation *presentation.pdf* in the main directory, and [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md) to run or deploy it.

Project Video - https://drive.google.com/file/d/1ZEA_O03Gq8QjcII3Z90umAkoO0gbd_Pn/view?usp=sharing

Sepolia Contract - https://sepolia.etherscan.io/address/0x3da3AA0f22F8c341472B82121662D5c4f81cDa0e
