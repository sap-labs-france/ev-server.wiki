# Introduction
To improve adoption of e-mobility, our customers want to take in charge home charging consumptions of employee vehicles.

# Job Stories
Here is a list of cases to solve in order to fulfill the
### homeStation management
**When I have installed my new homeStation I want to be guided to enroll it so I can administrate it in CA.**

**When my homeStation is enrolled I want to access its configuration on CA so I can administrate it from anywhere.**

**When I go to my history page I want to filter home transactions so I can easily follow refund statuses**

### Employee usage of homeStation
**When I use my badge on my homeStation I want to be notified so I can choose to refund it or not.**

**When I use my badge on my homeStation I want to automatically be refunded so I do not have to care about it.**

**When I am charging my car with a homeStation I want to see the current session on CA so I can follow the load**

**When a colleague use his badge on my homeStation I want to be refunded without impact on my benefit in kind so I do not have to care about it.**

### Foreigner usage of homeStation
**When someone use another badge on my home station I want to be notified so I can choose to allow it or not.**

**When someone use another badge on my home station I want CA to accept it so I can choose to allow it or not.**

**When someone use another badge on my home station I want CA to not refund it so I do not have to care about it.**


## enrolment
1. The user goes to CAngels charge@Home page
1. The user chooses to add a new station
1. The user receives a mail containing required information
1. The user enters the information on his charging station web interface
1. The user goes to CAngels charge@Home page
1. The user can see the enrolled home station **as pending state**
1. The user uses an authenticated badge to start a charging
1. The user goes to CAngels charge@Home page
1. The user can see the enrolled home station **as active state**

## A user wants to see his home transactions
1. The user goes to CAngels transaction history page
1. The user clicks on the toggle 'home only'
1. The user views his home transactions

## A user wants to declare his first home transaction
1. The user goes to CAngels transaction history page
1. The user clicks on the toggle 'home only'
1. The user finds the transaction to refund
1. The user is asked to allow CAngels to access his data on Concur
1. The user accepts to allow it
1. The user is notified that the refund is accepted

## A user wants to declare a refund of his home transactions
1. The user goes to CAngels transaction history page
1. The user clicks on the toggle 'home only'
1. The user finds the transaction to refund
1. The user click on the refund button
1. The user is notified that the refund is accepted

# Requirements
