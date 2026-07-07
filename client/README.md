# Krypt Client Application

This is the front-end React application for Krypt, a Web 3.0 blockchain application built with Vite and Tailwind CSS. It communicates with the Ethereum blockchain via MetaMask using Ethers.js.

## Directory Structure Overview

*   `src/components`: UI components including the Welcome panel, Transactions overview, Services information, and Loader animations.
*   `src/context`: React Context provider (`TransactionContext.jsx`) which manages MetaMask state, handles form submissions, and interacts with the deployed Solidity contract.
*   `src/hooks`: Custom React hooks, notably `useFetch` for loading dynamic transaction GIFs.
*   `src/utils`: Utilities like address shortening, dummy data, ABI definition, and constants.

## Setup & Running

For setup details, environment configuration, and running the development server, please refer to the main [root README.md](../README.md).
