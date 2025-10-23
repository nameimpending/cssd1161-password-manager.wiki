
# User Stories & Acceptance
## Context
This section will be covering user stories(the problems that users of our websites might face and what they might expect from our website). The acceptance criteria aspect of this section is to show what a user expects when they open our website, and what scenarios should happen when they interact with certain things.
## Content
|User Story     |Acceptance Criteria|
|---------------|-------------------|
|As a software engineer, I want to be able to remember and manage my passwords efficiently so that I don’t waste time recovering and changing them so often.|Given I open the website, when I press on “passwords”, then I should be able to see a list of my passwords and the respective usernames they correspond to.|
|As a senior, I am not very experienced with technology and find it hard to keep track of how to log into websites. |Given I use the website, when I look at the password list, then it should not be difficult for me to tell which login is which |

## Next Steps
- [ ] Make sure features offered by website fit criteria (Eric, 10/14/2025)

# Architecture
## Context
This document covers the design and architecture of the project.
## Content
### Design flow:
- Login page: Contains a username and password field, as well as an option to create a new account instead of logging into an existing one. Once you log in, you go to the Main page.
- Main page: Contains the list of logins for each service. They are hidden initially but you can click them to show the password and username. There is an option to Upload a new username and login.
- Upload page: Fields for uploading username, service, and password. Will lead you back to the Main page once done.
## Next Steps
- [ ] Create base html pages for each page
- [ ] Create basic stylesheet info
- [ ] Create log-in system
# <Content Data>
One line summary: This is the repo for our online password manager software.

<<<----====+====---->>>

• One person “publishes” by copying the merged `/docs/design/*.md` into Wiki
pages and wiring up the Wiki Home navigation.
Note : Refer to addendum below to see how these documents can be merged and
published to wiki with navigation.
Starter Markdown template for each design subsection (copy into your file):
# Data & Content
## Context
This file contains the data that the password manager needs to operate
## Content
- Main user account
- Sites for passwords
- Usernames(if they exist) for the sites
- Passwords associated with the sites/usernames (Note: multiple passwords and usernames should be able to exist under 1 site)
- Extra: if possible have the password manager interact with other browsers to request information and sync data

## Decisions (if any)
- <Decision> — Daniel, 2025-10-07
## Next Steps
- [ ] <Action 1> (owner, due date)
- [ ] <Action 2> (owner, due date)

# Risks & Constraints
## Context
This section will be covering the risks and constraints of users who will be using our website. Risks coiuld include problems/pains that a user might face which would lead them to wanting to use our website. This section will also contain some risks that users may face when using our website.
## Content
### Pains/Constraints
- Pain/Constraint1 : Users have trouble keeping track of their passwords and frequently get them mixed up
- Pain/constraint 2: Users must have convenient, easy access to passwords for certain services without connection issues 
### Risks
- Data breaches: If a user's database is hacked then the hacker could gain access to all of their stored passwords
- Phishing: Attackers could potentially create a fake version of the website to trick users into entering their information.
- Insider Threats: If admins/developers of the website are able to see stored data, they could misuse the user's information.

## Next Steps
- [ ] Consider how we can modify the website to attend to these constraints (Eric, 10/14/2025)
- [ ] Consider creating a better security system (Eric, 10/14/2025) 

# Proposal
https://yuoffice-my.sharepoint.com/:w:/g/personal/tyr_yorku_ca/ETJQ1yhsveVBuenl9TBHWuMBwz16L3PxjmUtUxx5icsJrA?e=8SaCxl