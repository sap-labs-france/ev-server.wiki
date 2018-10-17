# Introduction
To improve adoption of e-mobility, our customers want to take in charge home charging consumptions of employee vehicles. 

With the management of personal homeStation in CA, charging transactions could be reimbursed (integration to define) to the employee. The benefit in kind remains the employee's responsibility.

# Job Stories
Here is a list of cases to solve in order to fulfill the
### homeStation management
**When I have installed my new homeStation I want to be guided to enroll it so I can administrate it in CA.**

User journey:
1. The user goes to CA charge@Home page
1. The user chooses to add a new station
1. The user receives a mail containing required information
1. The user enters the information on his charging station web interface
1. The user goes to CA charge@Home page
1. The user can see the enrolled home station **as pending state**
1. The user uses an authenticated badge to start a charging
1. The user goes to CA charge@Home page
1. The user can see the enrolled home station **as active state**

**When my homeStation is enrolled I want to access its configuration on CA so I can administrate it from anywhere.**

User journey:
1. The user goes to CA charge@Home page
1. The user click on section "My chargers"
1. The user select the charger to configure
1. The user can change his charger configuration

**When I go to my history page I want to filter home transactions so I can easily follow refund statuses**

User journey:
1. The user goes to CA transaction history page
1. The user clicks on the toggle 'home only'
1. The user views his home transactions only
1. The user views status of each transaction

**When I go to my history page after having charging my car I want to filter home transactions not refunded so I can ask to refund some**

User journey:
1. The user goes to CA transaction history page
1. The user clicks on the toggle 'home only'
1. The user filters transactions to be refunded only
1. The user select transactions to be refunded
1. the user confirm his selection
1. the user sees his transactions with **state pending**

### Employee usage of homeStation
**When I use my badge on my homeStation I want to be notified so I can choose to refund it or not.**

User journey:
1. The user approach his badge to his homeStation
1. The user plug his car
1. The user charges his car
1. The user unplug his car
1. The user is notified that a transaction could be refunded

**When I use my badge on my homeStation I want to automatically be refunded so I do not have to care about it.**

User journey:
1. The user approach his badge to his homeStation
1. The user plug his car
1. The user charges his car
1. The user unplug his car
1. The user is notified that a transaction has been refunded

**When I am charging my car with a homeStation I want to see the current session on CA so I can follow the charging**

User journey:
1. The user approaches his badge to his homeStation
1. The user plugs his car
1. The user charges his car
1. The user goes to CA charge@Home page
1. The user click on his homeStation
1. The sees the detailed progression of the current session

**When a colleague uses his badge on my homeStation I want to be refunded without impact on my benefit in kind so I do not have to care about it.**

User journey:
1. The colleague approaches his badge to user's homeStation
1. The colleague charges his car with user's homeStation
1. The user goes to CA transaction history page
1. The user clicks on the toggle 'home only'
1. The user sees his transactions with **state refunded**
1. The user is not impacted with benefit in kind on his payroll statement
1. The colleague goes to CA transaction history page
1. The colleague clicks on the toggle 'home only'
1. The colleague sees his transactions with **state refunded to party**
1. The colleague is not refunded for this transaction
1. The colleague is impacted with benefit in kind on his payroll statement

### Foreigner usage of homeStation
**When someone use another badge on my home station I want to be notified so I can choose to allow it or not.**

**When someone use another badge on my home station I want CA to accept it so I can choose to allow it or not.**

**When someone use another badge on my home station I want CA to not refund it so I do not have to care about it.**
