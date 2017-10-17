# Architecture Brief Overview: 

Xeverr is a reputation system powered by smart contracts in an Ethereum blockchain built to empower the independent workforce. The way it works is that it consolidates all the fragmented information (performance, rating score, revenue generated) about independent workers on different platforms on a decentralized database. 

For the user: Once the data is migrated from the other platforms, it then integrates into the smart contract based reward system and derives a consolidated performance measure of all platforms corresponding to each user  – An Immutable live CV. 

For business: Data gathered from all the users on the blockchain will be consolidated on a separate UI (same database) for paid members to access as analytics and hiring purposes.  

All the database will be stored on a private permissioned Ethereum Blockchain that will be performing the following tasks: 
* The database recording 
* The reward system governing 
* The database storage (spread on to different users) 

## Main Elements: 

**The Asset:**  The asset is 1 user’s database. 
There are Seller and Buyer users. 
	Sellers: Are users who offered services on platforms 
	Buyers: Are users that buy services on platforms 
A user could be both a seller and a buyer. 

**The Database:** Stored on a private/ permissioned Ethereum Blockchain –  not SQL rather a  custom database. 

The database does not stay in a finite state as the smart contracts update the network based on cumulative calculation of gathered ratings. 

**Associated Accounts:** Data entry to the Blockchain: 
Data entry to the blockchain is done by users giving permission to access their rating data from different platform. Platforms to be optionally accessed: 
* Freelancer 
* Uber 
* Airbnb 
* Github 
* Upwork 
* E-bay 
* Simply Hired 
* Task Rabit 
____________________________
* MVP2: Facebook Graph API (to extract reputation data of organizations and groups) 
____________________________

Data entry permits to the blockchain could change as users add more associated accounts to the blockchain.
Associated accounts can be plugged and unplugged, but the history data stays on the blockchain.

**The UI:** the UI will be separated into two: 

User UI: 
A consolidated performance and the creation of a live CV for an independent worker and their standing among peers in the network that is viewed by prospective employers. 

Business user UI: 
There will be two side to the business user interface: 

* An analytics tool that shows trends and performance indicators of the independent workforce under the credibility of the blockchain.  *The analytics will take into accordance the level each user is at and their performance at that level, through the proper classifications. 
* The ability to perform query and search for employees based their needs



# Smart Contracts:

Think of the smart contract as a live immutable CV. It is suppose to document the information sellers and buyers grant the network from different marketplaces and platforms and compute their place in their place in the network through a classification of levels. 

## Record users’ history: 

* History of overall performance 
* Ratings History 
* Contribution History 
* Calculate average rating of the User. _(User Av. Rating = SUM of all /Number of Rating)_ 
* Calculate overall performance score. 


## Calculate overall performance score:

The overall performance score is based is measured while taking into consideration the number of jobs that the overall network performance and the number of contributions to each platform. 

_WIP (Rating on Platform 1). (Number of contribution on Platform1) + (Rating on Platform 2). (Number of contribution on Platform2) + …_


## Calculate eligibility to move up on the levels: 

The Levels are meant to help employers understand and properly qualify each user based on his conditions and to enable the users themselves to standout in a fair environment.

Each user could move up the levels based on their overall performance score   

There are 4 Levels users (sellers and buyers) could rise t: 

* Beginner Level: Overall performance of 0 – 25% (criteria based on by reaching the needed score)
* Level 1: 25% - 50% (criteria based on by reaching the needed score)
* Level 2: 50% - 75% (criteria based on by reaching the needed score)
* Level 3: 75% - 90% (Criteria based on Standard Variance)
* Level Pro: 90 % - 100% (Criteria based on Standard Variance) 


### Calculation method after level 2 
Using standard deviation each user’s overall performance score is taken into consideration to find the standard variance compared to peer users on each levels. On the network the performance score will be measured by percentage. 

Consider the below sellers on level 2 with the following ratings:

	
| User | Average Rating | Mean  | Average Rating - Mean) |
| :---         |     :---:      |     :---:      |         ---: |
|1	| 75 | 62.5 | 12.5  |					
|2	| 50 | 62.5 | -12.5 |				
|3	| 55 | 62.5 | -7.5  |					
|4	| 60 | 62.5 | -2.5  |					
|5	| 70 | 62.5 | 7.5   |					
|6	| 65 | 62.5 | 2.5   |					
|Total  | 375 |	    |0 |						


According to the current performance of the network on the Level 2, Users 2, 3, and 4 will not move on to the next level. If the network performs better or differently users 1, 5 , and 6 might overtake their peers to the next level. 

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
     standard deviation: 2.430499811424252
     85th percentile: 10
     histogram { values: [ 86, 159, 253, 335, 907, 405, 339, 270, 146, 100 ],
       bins: 10,
       binWidth: 1.05,
       binLimits: [ 1.75, 12.25 ] }
     */







***
