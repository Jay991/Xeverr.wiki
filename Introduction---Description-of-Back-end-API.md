Xeverr is an open-source decentralized micro-job engine base on Ethereum blockchain. We use distributed Smart contracts to authenticate transactions and to keep a distributed record of labor that empowers the independent workforce in way that is transparent to the public. 

At the same time the blockchain offers a proof-of-ownership of the content shared within the network. 

### ****Objects:**** 

**Gigs:** Services offered on the Network. 

**Sellers:** Are users who perform services through Gigs on the Network  

**Buyers:** Are users who purchase services on the Network  

**Gig Page:**  Is where the Seller can define their Gig and the Gig’s terms, and the buyer can purchase the gig and create and order. 

**Gig Repeat Order:** Are additional quantities of unique orders from the Seller’s Gig. 

**Gig Add-ons:** Are additional services offered on top of the Seller’s Gig for an additional fee defined by the Seller. 

**Gig Bundles:** Allow Sellers to offer services in the different formats and prices. Bundels can include upgrades, which lets Sellers price their service for a basic price of over 5$. 

**Custom Offers:** Are requests made by a Buyer to receive a Custom Offer from a seller. 

**Orders:** Are an event when all the requirement of the Smart Contract are meet. 

**Order Page:** Is where Buyers and Sellers communicate with each other in connection with an ordered Gig. 

**Revenue:** Is the money the Seller earns when Order is submitted. 

**Sales Balance:** Is cleared revenue from completed orders for the Sellers to withdraw or use to purchase Gigs.  After Substrating 10% for network upkeep. 

**Shopping Balance:** is shopping credit collected from cancelled orders to be used for purchasing Gigs. 

## **Smart Contract:**

Think of the smart contract as an live immutable CV. It is suppose to document the information we gather on the sellers. It should contain the following recored data on sellers: 
* The seller's order completed history. (Tasks completed - Organized in pecentages - ex.:60% logo design, 40% Copywriting
* Types of gigs/ services offered history 
* Rating score history 
* Cancelation rate history 
* Late submissions history 
* No submissions history 
* Sales volume history (in all currencies, crypto, fiat...)
* Reported main profession history (he was a designer on 10/10/2017 than he changed to programming 05/01/2017)

*history is time and quantity. 

The smart contract would act to insure the level system through the ratings formula, the cancelation rate, and the number of orders taken by a seller at every stage. 

Keep in mind the type of content, we intially discussed, that constiute assets on the blockchain: video, audio, images, written content  (in a container or without)- meaning righting a box can be considered a submission. 

## Rules: ***Subject to further additions***

If a buyer accepts an offer from a seller than the time stamp is register on the smart contract. 

If seller is late more than 3 days in completing the task over than the registered deadline than the smart contrast marks 1 time late on the ledger and the rating feature is disabled for the seller. (only review) 

If a seller cancels the order than the smart contract marks 1 canceled order into cancellation rate formula. 

If a buyer submits the contract than the money automatically is deducted from the wallet. (the smart contract registers the amount as revenue.

If a buyer rates a seller after an order is complete then the smart contract marks the rating in the sellers rating formula. 

If a seller does not submit anything then the smart contract registers 1 incomplete order.  
***Subject to further additions***



## Posting a Job:

Perquisites: (information considered by the smart contract to launch an request post in the network that the Buyer needs to fill in) 
* Category (graphic design, writing, programming…) 
* Description of work or small bio 
* Time frame (when is the task needed) 
* Budget 

When the request is posted than the seller can send offers. If the buyer orders an offer than he must place the money is his wallet in advance. 

## **Reward System:**

******Rating Calculation******

On the Network, each 5 star rating is 100 percent. Then 1 star rating would be 20%

     5 star = 100%
     4 star = 80%
     3 star = 60%
     2 star = 40%
     1 star = 20%

It is not possible for a buyer to rate less than 1 star. Unless the Seller is late and the Buyer cannot rate after the Deadline is past, then the Buyer can leave a review. 

Consider a new Seller X and the first Buyer left a 5 star rating, the Seller’s overall ratings
would be 100%. If the Sellers keeps getting five star ratings, the overall rating will remain 100%. 

So a Seller X with a total of 25 orders completed: 

| Stars | Sales | Total Points |
| :---         |     :---:      |          ---: |
| 5 stars   | 18     | 1800    |
| 4.5 stars     | 3        | 270      |
| 4 stars     | 2        | 160      |
| 3 stars     | 2        | 120      |
| Total     | 25        | 2350      |

Seller X Rating Score:  2350/25= 94%


## Cancelation Rate Score

The cancelation score is based on the cancelation rate of a seller relative the community’s average cancelation rate.

Cancellation rate: Cancelation/ Sum 

Cancellation Score Formula: Cancelled:SUM / Opportunity.Opportunity__c:SUM
So the cancellation score takes into consideration the sum of cancelation rate on the whole network. To portray a score that is fair to behavior on the network.  


## Sales Volume Score: (Normalization by Variance)

All sellers’ sales volume score is recorded constantly on the blockchain but is not taken into consideration until the Seller reaches level 2 where passing on the Pro Level 3 depends on the performance of the seller relative to the overall performance of the network. Same goes for remaining in staying in Level 3. 
This makes competition very acute at Level 2 and 3, and makes sure the levels are granted based on a fare mathematical bases. 

The sellers sales volume score is set the variance between the mean sales performance on the level and the sales performance of a given sellers.  

Say you have total of 6 Sellers on the network:

| Seller | Sales Volume | Mean  | Variance=(Sales Vol - Mean) |
| :---         |     :---:      | :---:    |     ---: |
|Seller | Sales Volume | Mean | Variance=(Sales Volume - Mean) |		 
| 1 |	300	| 350	| -50 |
| 2 |	500	| 350	| 150 |
| 3 |	600	| 350	| 250 |
| 4 |	200	| 350	| -150 |
| 5 |	200	| 350   | -150 |
| 6 |	300	| 350 	| -50 |                                    . 	
|Total | 2100	| NA | 0 |



According to the current performance of the network Sellers 2 and 3 will meet 50% of the criteria to proceed to ProLevel 3. If the network performs better at Level 3 and seller 2 and 3 don’t meet the performance standrad, the smart contract will downgrade them to Level 2. 

Example of a fairly light statistical package. Works with numeric arrays, and will automatically filter out non-numeric values and attempt to convert string numeric values
 var stats = require("stats-lite")
 
    var dice = require("dice")
 
    var rolls = []
    for (var i = 0; i < 3000; i++) {
      rolls.push(dice.sum(dice.roll("2d6")))
    }
 
    console.log("sum: %s", stats.sum(rolls))
    console.log("mean: %s", stats.mean(rolls))
    console.log("median: %s", stats.median(rolls))
    console.log("mode: %s", stats.mode(rolls))
    console.log("variance: %s", stats.variance(rolls))
    console.log("standard deviation: %s", stats.stdev(rolls))
    console.log("85th percentile: %s", stats.percentile(rolls, 0.85))
    console.log("histogram:", stats.histogram(rolls))
 
    /* Your exact numbers may vary, but they should be pretty similar:
    sum: 21006
    mean: 7.002
    median: 7
    mode: 7
    variance: 5.907329333333325

_Source: https://www.npmjs.com/package/stats-lite _

Mean Calculation: http://mathjs.org/docs/reference/functions/mean.html

## Levels Criteria

The smart contract would act to insure the level system through the ratings formula, the cancelation rate, and the number of orders taken by a seller at every stage. 

There are 4 levels to compete for: 
* New Seller
* Level 1
* Level 2
* Pro Level 3

**New Seller**
Abilities:

* 7 active Gigs 
* Gig Bundles (3 options 5$, 10$, 20$) – out of the seven is able to offer 2 Bundle Giges. 
* 7 Customer Offers to be sent to Buyers
* Extra Fast services 

Criteria to move on to Level 1:
 
| Criteria | Requirements | % of criteria |
| :---         |     :---:      |          ---: |
|Rating Score | (4star)>80% | (50%) |
|Orders completed | > 10 | (25%) |
|Cancelation rate | < 25% | (10%) |
|Active days on network | > 30 | (15%) |

* 30 days active on the network 
* Completed 10 individual orders to different sellers. 
* Keep up a 4 star rating 
* Have a low cancelation rate   


**Level 1**
Abilities: 

* 15 active Gigs 
* 4 Gig Bundles ( 5$, 10$, 20$, 40$)
* Send Custom Offers 

Criteria to move on to Level 2:

| Criteria | Requirements | % of criteria |
| :---         |     :---:      |          ---: |
| Rating Score | (4.5star)>90% | (50%) |
| Orders completed | > 50 | (25%) |
| Cancelation rate | < 30% | (10%) |
| Active days in Level 1 | > 60	| (15%) |	

* Completed at least 50 individual orders in a 2 month period. 
* Maintain a 4.5 star rating 
* Have a low cancellation score (< 30%) 
 

**Level 2**
Abilities:

* 20 Active Gigs 
* 5 Gig Bundles ( 5$, 10$, 20$, 30$, 40$)
* Send Custom Offers 

Criteria to move to Pro Level 3:

| Criteria | Requirements | % of criteria |
| :---         |     :---:      |          ---: |
| Rating Score | (4.7-5)<94% |	(50%) | 
| Cancelation rate score | <40% | (10%) |
| Volume Sales | Var Pass |(40%) |


•	Maintain a high star rating (4.7 -5 star rating) 
•	Have a low cancellation rate   
•	High Volume sales 
	
 
**Pro Level 3 **
Abilities 
•	50 active Gigs
•	6 Gig Extra (5$, 10$, 20$, 30$, 50$, 60$) 
•	Send Custom Offers 


Criteria to stay in Pro Level 3  
			
| Criteria | Requirements | % of criteria |
| :---         |     :---:      |          ---: |
| Rating Score    | (5)<99%    | (50%)  |
| Volume Sales      | Var Pass     | (50%)  |

Start Date: Sept 15th 
Delivery Date: TBD  








***
