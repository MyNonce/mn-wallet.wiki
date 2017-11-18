The purpose is to have a Bitcoin wallet that receives coins and exchanges those coins to USD through an exchange API.

The wallet features
* Listens to a (BTC) wallet address designated to receive coins from mining operations
* Records mined transactions 
  1. when the proceeds were received
  2. the value in USD
* Integrates with Coinbase and GDAX
* Exchange mined coins for USD
* Records the exchange transactions
  1. when the transaction occurred
  2. the exchanged amount
  3. the loss/gain
