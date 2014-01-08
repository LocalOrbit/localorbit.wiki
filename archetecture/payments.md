# Payments

Top level description of money and out of Local Orbit:
https://www.evernote.com/shard/s19/sh/26c82ade-4056-477a-9452-1efc0361e1f3/503e8d876c7b3a2cce3faef4304623d1

Link to ACHWorks API documentation: https://www.evernote.com/shard/s19/sh/ff1e09d0-8546-40d4-83c6-a084916f304a/3d6db760838960dafd2237d1a8ac30cf

## Types

* Buyer pays Local Orbit
  * ACH
  * Credit card
* Buyer pays Market
  * PO > converts to an invoice

* Buyer pays Seller? (this is not a current function unless the seller is the Market; it is on the roadmap for future)
  * PO
* Local Orbit pays Market
  * ACH
  * Paper check (rare)
* Local Orbit pays Seller (for Automate Plan)
  * ACH
  * Paper check (rare)

* Market pays Local Orbit  (a market is a site with a subdomain)
 * Monthly or annual service fees - flat rate/discounted for annual up front payment

* Seller or Market pays Local Orbit
  * Transaction fees - percentage of sales and other fees, including delivery fees
  * Credit Card fees - if accepted - fees vary per service tier
  * ACH fees - 60 cents per transaction (charged per seller if multiple sellers on one order)

* Market pays Seller
  * Outside system (tracked?) > yes - part of the financial tools - major feature

## Timing

* Buyer pays on order creation
  * ACH > this is what we want to encourage more of
  * Credit card > most common
* Buyer pays on delivery/pick up (less common)
  * PO? 
  * Other? >> A PO should be able to be turned into a COD invoice 
* Buyer pays on invoice terms
  * Direct payment - only - this can be recorded on the site when funds collected. 
  * ACH through Local Orbit (not currently, but could add in future)
  * Credit card through Local Orbit (not currently, but could add in future)

* LO Pays Sellers (Automate Plan)
  * Weekly (currently Wednesdays) - for all orders marked delivered, after a 24 hour waiting period for buyer complaints

* LO Pays Markets (if using LO credit card or ACH services)
  * Weekly (currently Wednesdays) - for all orders marked delivered, after a 24 hour waiting period for buyer complaints

* Market pays LO (transaction fees for PO's)
  * ?