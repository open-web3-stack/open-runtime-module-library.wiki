The Open Runtime Module Library (ORML) is a collection of community maintained, common-good Substrate runtime modules. It aims to provide application building blocks that are common for specialist chains.

When we are building Laminar - synthetic asset & margin trading chain, and Acala - stablecoin & staking derivative chain, we realized they share some common requirements

- compatible and reusable multi-currency support
- oracle infrastructure to provide quality of service e.g. prioritized transaction process and favorable transaction costs, and generic interface for data collection and aggregation
- generic and extensible auction module
- misc utilities like FixedU128 and linked item

So we did the work to abstract and generalize all these common goodies, and now open it up to share with the wider communities to use, change and build upon. 

- Check out [the Step-by-Step guide](https://github.com/open-web3-stack/open-runtime-module-library/wiki/xtokens) for making XCM cross-chain fungible asset transfer available on your parachain