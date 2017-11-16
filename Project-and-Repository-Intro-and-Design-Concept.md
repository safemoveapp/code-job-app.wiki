**### ## ### Project Name/ Site Name:		“Coding Jobs” **
					By Team Sloth

Intro:   We are the Team Sloth and wish to take this chance to introduce you to our website, titled “Coding Jobs”.   The members (Jason,  Ren,  Brennen, Kevin) put into some significant work  and collaborated to launch this project, and thanks to their effort and time.

Concept:  The “Coding Jobs” site purpose is for the site user to be able to search tech jobs available in the city/state that they wish, and after getting a list of jobs, further drill down to the location of the job/company.  This way, the user can easily visualize the location of the job on map while exploring the job detail. 
Motivation:  As we ourselves will be starting to search for coding jobs as this bootcamp progresses,  we thought we can build something that’s relevant to what we will be doing and actually be able to make some use out of it.

Design Process:   WE had collaboration scheme set up in order to build the site. The work was divided into 4 work packages:  
(1). Wireframe/design/structure of the overall site, including UI standard.   
(2).  API to get job data and logic to handle them for display  
(3). Detail page to display the individual job data on dynamic carousel/card.  
(4).  Drill down from each job to display map using another API.   We had scrum each day to check progress on each work package, and toward the end, merged all the individual work pieces and did integration testing for launch.

Technologies Used:   
(1) Material for UI,  
(2) Slick for dynamic Carousel/Card to display each job info 	
(3) Dice (job site) API 
(4) Google Map API

Demo:  
(1) User visits the main site and views the entire page ->
(2) Enters city, state (Irvine, CA) -> 
(3) Click Search and navigate to the next page  => 
(4) View carousel of relevant job listing =>
(5) select a card and click to view the job location on google map on the same page => 
(6) Select another card and view the location
Possible Improvements:   3 improvements can be made on the current site.  
(1) In addition to the Map drill down, we can drill down from the job card to get/display further detail on the job, such as requirements or description, which is currently in html content format.  Since the returned html seems to be structured same for all job detail, we can parse the html and extract each section of interest to display.   
(2) Build a function to be able to contact (email or message) the company that posted the job directly from the site. Basically, add “Contact” link on the job card to open up email app.  
(3)  Add a function for user to sign and become a member.  That way, the previous user searches and activities can be saved, and send marketing emails to the user. 

Check List of Requirements:
•	Must use at least two APIs  =>  1. Dice API,  2. Google Map API
•	Must use AJAX to pull data => Dice API uses AJAX to pull job listing
•	Must have one pull requests => Had at least one pull request for code merge
•	Must utilize at least one new library or technology  => Used Materialize and Slick
•	Must have a polished frontend / UI  => Used photoshop for graphics and Materialize for UI
•	Must meet good quality coding standards  => Yes. Reviwed
•	Must NOT use alerts, confirms, or prompts  => checked nothing was used.
•	Must have some sort of repeating element => Array of job info and use carousel for display
•	Must use Bootstrap or Alternative CSS Framework  => Used Materialize
•	Must be Deployed (Github Pages)  => Deployed on Team Sloth github
•	Must have User Input Validation  => Validates if the search input is not null

// QED