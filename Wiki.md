**Welcome to the blockchain-go-flutter-starter wiki!**

스터디원들과 공유하기에 좋은 내용들 같이 적어주세요!😄

# Solana
- Install the Solana Tool Suite: https://docs.solana.com/cli/install-solana-cli-tools
  - Ethereum Geth처럼 Command line으로 쉽게 계정 생성 및 관리를 할 수 있도록 도움을 줌
- Solana Token Program: https://spl.solana.com/token
  - Solana에서 FT, NFT를 토큰을 만들어보자. 우선 위 Solana cli가 설치되어 있어야 함
- Term
  - Lamport: Klaytn에서 Peb과 같은 단위. Solana에서 단위가 SOL로 불리는데 Lamport는 0.000000001 SOL의 가치를 지님

# Cosmos
![cosmos breif explanation](/assets/cosmos/COSMOS-1.png)

조사해본 결과. cosmos는 cosmosSDK를 활용해 tendermint core기반의 블록체인을 생성하고, 이걸 IBC라는 프로토콜을 활용해 cosmos hub에 연결하는 구조.
사용하려면, 나의 블록체인을 만들고 여기에 기능들을 구현후에, IBC protocol로 cosmos hub과 연결해야되는 것처럼 보임. 
대표적인 예가 Ethermint인데, EVM을 cosmos쪽에 붙여서, 이더리움 smart contract를 실행하고 토큰 transfer같은 경우에 IBC를 통해 다른 블록체인과 연결시켜줌.

참고 자료.

- Cosmos doc
cosmos 블록체인을 실행시키기 위해 알아야 하는 내용들 (Core concepts) 
https://docs.cosmos.network/master/core/baseapp.html

- Startport Tutorial (체인을 만들어주는 SDK로, blockchain을 생성하기 위해서 알아야함)
https://docs.starport.network/

- CosmosSDK Tutorial (Startport, CosmoWasm과 같이, cosmos blockchain서비스를 만들기 위해 필요한 SDK들의 모음)
https://tutorials.cosmos.network/hello-world/tutorial/

- CosmosHub Doc (ATOM으로 굴러가는 cosmos체인에 연결하는 방법에 대한 내용)
https://hub.cosmos.network/main/gaia-tutorials/deploy-testnet.html  

- CosmoWasm (cosmos체인에 smart contract를 실행할 수 있는 블록체인을 생성하게 해주는 SDK)
https://docs.cosmwasm.com/docs/1.0/architecture/composition