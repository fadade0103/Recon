 Recon Intelligence Dashboard

A realtime onchain intelligence dashboard built on Clarity that aggregates market data to reveal whale movements, market patterns, and emerging opportunities.

 Overview

Recon is a comprehensive smart contract system designed to track and analyze onchain activity at scale. It monitors whale movements, creates market signals, manages token metadata, and discovers emerging market opportunities  all in realtime on the blockchain.

 Features

 🐋 Whale Activity Tracking
 Monitor large account transactions and volumes
 Calculate dynamic risk scores based on transaction patterns
 Track last active block height for engagement analysis
 Aggregate total volume and transaction counts per whale

 📊 Market Signals
 Create market sentiment signals with confidence scoring (0100)
 Realtime signal status management (active/inactive)
 Signal creator tracking for accountability
 Timestamp recording for historical analysis

 🪙 Token Intelligence
 Register and maintain comprehensive token metadata
 Track realtime pricing in USD
 Monitor market capitalization and 24h trading volume
 Update pricing data with blockheight timestamps

 🎯 Opportunity Discovery
 Identify emerging market opportunities across categories
 Probabilitybased opportunity assessment (0100)
 Potential return calculation and tracking
 Discovery attribution to enable community insights

 Contract Functions

 Public Functions (Admin Only)
 trackwhaleactivity(whaleaddress, volume, transactioncount)  Record whale activity
 updatesignalstatus(signalid, isactive)  Manage signal states
 registertoken(symbol, contractaddress, priceusd, marketcap, volume24h)  Register new tokens
 updatetokenprice(tokenid, newprice, newvolume)  Update token market data
 transferadmin(newadmin)  Transfer contract administration

 Public Functions (Any User)
 createmarketsignal(signaltype, confidence)  Create market signals
 discoveropportunity(title, category, probability, potentialreturn)  Submit opportunities

 ReadOnly Functions
 getwhaleactivity(whaleaddress)  Query whale data
 getmarketsignal(signalid)  Retrieve signal details
 gettokenmetadata(tokenid)  Get token information
 getopportunity(opportunityid)  View opportunity details
 getsignalcount()  Total signals created
 getopportunitycount()  Total opportunities discovered
 gettokencount()  Total tokens registered

 Data Structures

 Whale Activity

{
  address: principal,
  totalvolume: uint,
  transactioncount: uint,
  lastactive: uint,
  riskscore: uint
}


 Market Signal

{
  signalid: uint,
  signaltype: stringascii(32),
  confidence: uint (0100),
  timestamp: uint,
  createdby: principal,
  active: bool
}


 Token Metadata

{
  tokenid: uint,
  symbol: stringascii(16),
  contractaddress: principal,
  priceusd: uint,
  marketcap: uint,
  volume24h: uint,
  lastupdated: uint
}


 Opportunity

{
  opportunityid: uint,
  title: stringascii(64),
  category: stringascii(32),
  probability: uint (0100),
  potentialreturn: uint,
  timestamp: uint,
  discoveredby: principal
}


 Error Codes

 Code  Meaning 

 100  ERRUNAUTHORIZED  Caller is not authorized 
 101  ERRINVALIDINPUT  Input validation failed 
 102  ERRNOTFOUND  Requested data not found 
 103  ERRALREADYEXISTS  Data already exists 

 Installation

1. Clone the repository
2. Ensure Clarinet is installed: curl proto '=https' tlsv1.2 sSf https://sh.clarinet.sh  bash
3. Initialize the project: clarinet new recon
4. Add the contract file to the contracts directory
5. Validate with: clarinet check

 Testing

Run the contract validation:
bash
clarinet check


Deploy to testnet:
bash
clarinet deploy


 Usage Example

clarity
;; Track a whale's activity
(contractcall? .recon trackwhaleactivity
  'SP1234567890ABCDEFGHIJKLMNOPQRSTUVWXY 
  u1000000000
  u150
)

;; Create a market signal
(contractcall? .recon createmarketsignal "bullishbreakout" u85)

;; Register a token
(contractcall? .recon registertoken 
  "STX"
  'SP1234567890ABCDEFGHIJKLMNOPQRSTUVWXY
  u250
  u5000000000
  u100000000
)

;; Discover an opportunity
(contractcall? .recon discoveropportunity 
  "DeFi yield farming"
  "DeFi"
  u75
  u300
)


 Security

 Rolebased access control ensures only authorized admins can modify critical data
 Input validation on all parameters prevents invalid data storage
 Use of readonly functions for safe data queries
 Proper error handling with specific error codes

 Contributing

Contributions are welcome! Please submit issues and pull requests to improve Recon's intelligence gathering capabilities.

 Licensed by MIT