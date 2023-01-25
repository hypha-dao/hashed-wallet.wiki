## Substrate Signing Request Standard and Spec

### Version
0.1 

### Overview
A Substrate Signing Request is a request to sign a substrate transaction. A wallet implementing this standard can create SSR URLs and process SSR URLs. 

### Properties

A SSR has the following properties:
- Chain ID - a substrate Chain ID (insert link) specifying the chain the transaction should be signed on
- Type - identity or sign - The default type is sign. Standard 1.0 will have an identity type request that allows a user to authenticate themselves using their substrate account key. 
- Callback URL - called for identity and also to inform a backend that a transaction has been made or has failed. 
- Transactions - a list of extrinsics calls with data parameters
- "signer" 
