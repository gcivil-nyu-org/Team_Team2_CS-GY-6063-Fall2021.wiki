# High-Level Context Diagram
![](https://github.com/gcivil-nyu-org/Team_Team2_CS-GY-6063-Fall2021/blob/develop/Wiki_Images/High-Level%20Context%20Diagram%20v1.3.png)

# User Personas

## User
Our app’s core users are those who suffer from restroom insecurity. Due to medical issues, disabilities, and other concerns, these people are reluctant to venture anywhere without assurance that a restroom will be readily available. Our app allows these users to make sure that clean, properly outfitted restrooms will be available near wherever they’re traveling. They can photograph, describe, and rate existing restrooms in the database, and they can propose additions and deletions.

## Business Owners
The business owners are those who want to maintain their business image and reputation on our app. Because each business/restroom is open for the users to post comments and questions, the business owners naturally want to have the ability to reply to questions and delete unfriendly or inaccurate comments.  In order to promote their business, the business owners would also like to promote their business to encourage people to visit their store by posting special discount info or coupons in the promotion section. Lastly, the business owners would like to have a way to communicate with the administrators to report abusive users. 

## Administrator
An administrator has to verify user and business owners identification details like email address, restaurant address and/or business license number. Administrators are responsible for continuously responding to users' and business owners' reports.

As per users and business owners feedback/ complaints, the Administrator needs to take appropriate action. If someone is continually publishing spam to your Page by leaving abusive comments and/or posts, the admin can use one of the several ways to prevent them from seeing or engaging with your Page entirely. Also the administrator can pin certain posts that answer specific questions or comments around a specific topic.


# Epics
## Account Registration & Management - User & Business Owners
Users and restaurants can register on our website by providing a username and password. They can reset their accounts if they forget the password. They can log in to our website with the accounts they created.
* As a user, I want to be able to create, modify, and delete my account profile.
* As a user, I want to be able to create an account by providing an email, username and password.
* As a user, I want to be able to log into my account using my username and password.
* As a user, I want to be able to reset my account via email if I forget my password or username.
* As a user, I want to submit supporting documentation to verify my physical disability so that my reviews have credibility and trust within the disabled community.


By claiming the restroom owned by a business, the restaurant will be able to edit the description, upload photos, add the checklists of accessible facilities and other features, and update important information such as operating hours and phone numbers.
* As a business owner, I want to sign up for a business account by providing a business email, business name and password.
* As a business owner, I want to log into my account using the business name and password.
* As a business owner, I want to reset my account via email if I forget the password.
* As a business owner, I want to customize the restroom view, including edit description and upload photos.
* As a business owner, I want to update the business profile such as the business name, location, business hours, and phone numbers.
* As a business owner, I want to add the accessibility and feature checklists.


## Search and Browse Restrooms - User
The user should be able to search for nearby restrooms based on address, the distance, cleanliness and features including but not limited to diaper changing table, accessible facilities, and so on. Also the user should be able to browse the detail information of the search results.
* As a user, I want to be able to find all the restrooms within a certain radius of a given address.
* As a user, I want to know what amenities are available within a given restroom.
* As a user, I want to know how clean a given restroom typically is.

## Rate and Review Restrooms - User
The users can not only just search and browse, they can also update these information or sharing their feedback to help other users getting more helpful and accurate information.
* As a user, I want to be able to help the user community by providing my own photographs, ratings, and descriptions of currently listed restrooms.
* As a user, I want to be able to help the user community by adding new restrooms to the database and removing those that no longer exist.

## Claim & Manage Property - Business Owners
The business owners are the service providers, and they should be able to claim their property and to some extend manage the information and react to the user feedback.
* As a business owner, I want to be able to report inaccurate or inappropriate comments by the user
* As a business owner, I want to be able to questions posted by the user
* As a business owner, I want to be able to report abusive user to the administrator
* As a business owner, I want to be able to choose image and write description to represent my business

## Promote Business - Business Owners
We want to create this app not only to help user find the restrooms they need, but also to help local businesses attract more potential customers by adding featured/on-sale product information, etc.
* As a business owner, I want to be able to promote my business
* As a business owner, I want to be able to provide discount information or provide special coupon to attract customers in the promotion section

## User Management - Administrator
* As an administrator, I should verify account details like email of users and email, address of business owners, and business license number..
* As an administrator, I should be updated with comments, posts or images that the users and business owners have reported.
* As an administrator, if someone is continually publishing spam to any page by leaving abusive comments and/or posts, the admin can use one of the several ways to prevent them from seeing or engaging with the page entirely.
* As an administrator, I want to stop users from abusing the database.


## Moderate User Posts & Photos - Administrator
 * As an administrator, I should verify any photos uploaded by users and business owners before publishing them on the website.
* As an administrator, I should be able to pin certain posts that answer specific questions or comments around a specific topic.
* As an administrator, I will take appropriate action based on users and business owner feedback/ complaints, posts and photos.

## List Public Restrooms - NYC Open Data
* As a free data source, NYC Open Data provides various public restroom locations through lists of libraries and park facilities.

## List Private Restrooms - NYC Open Data
* As a free data source, NYC Open Data provides various private restroom locations through its list of restaurant inspections.