

In this document we will determinate how our process of QA will work, how we will classify the bugs and how we will fix   them.  

# BUG CLASSIFICATION: 

In Age of Empire II Defence we will classify the bugs by priority and severity, then we will give every bug a status:   

## Priority:

Priority will indicate the urgency with which it would need to be fixed. There are 4 types of priority:  

- P1 (Critical): This has to be fixed immediately. Entire functionality is blocked and no testing can proceed as a result   of that.  
- P2 (High): Feature is not usable as it’s supposed to be.  
- P3 (Medium): It is an issue that must be solved as it can cause problems in the future.  
- P4 (Low): Remains an issue but by its nature is not a problem that needs to be addressed immediately, they are usually   cosmetic problems  

## Severity:

Severity would indicate the effect it has on the system in terms of its impact.    

- S1 (Critical): A defect that completely blocks testing of the product is a critical defect.  
- S2 (Major): The functionality does not work as it should or is very far from working as it should.  
- S3 (Moderate): A slight defect, but still exhibiting an unacceptable behaviour on the functionality.  
- S4 (Low): A minor error that minimally affects the functionality.  

## STATUS:

When we have set the priority and the severity we will classify them depending on its status. The status will be   classified by the QA leader. The bug status is a mark that tells us in which situation is that issue in progress.  
Different status:  

- New: The issue passes into the hands of the QA leader to give its approval.  
- Assigned: The issue passes into the hands of the developer lead to assign it to another developer.  
- Work in progress: The developer has been assigned and it’s working to solve it.  
- To verify: The QA leader has to check if the issue has been solved.  
- Duplicated: In case we find a duplicated error.   
- Wontfix: The issue described is a bug which will never be fixed.  
- Could not reproduce: If developer is not able to reproduce the bug by the steps given in bug report by QA.  
- Needs more information: If developer is not clear about the bug reproduce steps provided by QA to reproduce the bug. QA   needs to be more specific and resend the issue correctly.  
- Rejected: The issue actually works according to the specifications and the fault is only due to some misinterpretation.  
- Reopen: Does not meet the requirements of QA and the problem must be solved.  	
- Closed: The problem has been solved.  

## BUG NOTIFICATION TEMPLATE:

To notify the bugs to the development team, we will use the following template above. Every time we are in playtest time,   when finding a bug, team will have to report it in GitHub with the issues.  

- Status: As we have explained before the status marks in which condition is the issue.  
- Title: Brief description of the problem.  
- Category: Here we indicate what type of problem it is (a problem in the UI, environment, movement, etc)  
- Detailed description: Here we explain in detail the issue we have found.  
- Steps to reproduce: The exact sequence of operations to recreate the bug.  
- Priority: As we said before the urgency the bug need to be fixed.  	
- Severity: The effect the bug has on the system in terms of its impact.  
- Screenshot: A snap shot of the application to show the error when it happened.  

### EXAMPLE:

- Status: Work in progress.    
- Title: Dead animation.    
- Category: Cavalier animation.    
- Detailed Descriprion: When NPC cavalier dies the animation doesn’t play.    
- Steps to reproduce:   
- Go to the round 2 when cavaliers’ waves appear.  
- Let the turret kill them.  
- Priority: P2.    
- Severity: S2.    

## Playtesting and Cycle:

In this section we will explain how we do the tests in the different stages of Age of Empires II Defence. All tests will   be done every major update.  
	
### Pre-Production:

The tests will be directed tests and their duration will be around 15 minutes. Directed tests are done when the   development team has specific areas of features of the game that they want the testers to focus on. In order to achieve   that, in pre-production stage, the member of the team doing the tests will be QA lead. The goal of this test is to   complete each action that is requested by the development team. In the following chart, we will determine how the process    in pre-production stage will be done.  

![](https://github.com/marcsamper/Project-QA-Image/blob/master/1.PNG)


### Alpha:

 The test will be directed test and their duration will be around 30-45 minutes. In contrast with the pre-production   stage, in Alpha, all the team will be doing tests. The goal of the test is the same as the pre-production stage, complete   each action that is requested by development team. In the following chart, we will determine how the process in Alpha   stage will be done.  

![](https://github.com/marcsamper/Project-QA-Image/blob/master/2.PNG)


### Beta:

The test will be exploratory testing and their duration will be around 45-60 minutes. With this method of testing, the   testers will not be guided by the production team. This is the best method to catch bugs that are unseen by programmers.   Many bugs are discovered by the unpredictability and diversity of testers play styles. In this stage, the testers will be      external players of the team. The the team can give tips when performing the exploratory test:  
This is the flow chart to determine how the process in Beta stage will be done:  	

![](https://github.com/marcsamper/Project-QA-Image/blob/master/2.PNG)


[Return to Start](#bug-classification)

