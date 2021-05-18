Welcome to the Screw the Review User Guide! This guide is for those who are interested in using our application. It provides a brief overview of the application, how to access it, information about features, how to report a bug and how to read about known bugs in the application. 

&nbsp;

# Screw the Review: Overview
Don't know what you want to do today? Screw the Review is a web application designed to provide you with new experiences by generating an experience based on a small selection of filters. In the Roulette feature, you will spin for a category that is used with location to provide an experience. In the search feature, you can select a keyword, location, price and search radius and an experience is returned matching those filters. The web application is also designed to be mobile-friendly, so you can take the application on-the-go. Screw that review and experience something new!

&nbsp;

# Running the Application
Screw the Review is a web application that can be accessed at <https://screwthereview.netlify.app/> from your favorite web browser on your phone or computer. 

&nbsp;

# Using the Software
This section will take you through using and navigating the major pages and features in Screw the Review. Some aspects of features are still under development as indicated in this section and will be available at a later date.

&nbsp;

## Landing Page
The landing page is the first page you will see as a user and gives a brief overview of the website. From here, you can use the cards on the right or the navigation bar to visit the other pages and features. There are two major components on this page:
1. **Log In/Log Out:** Screw the Review uses Auth0's secure user management system to allow you to create a profile. Select the yellow "Log In" button to start the process of creating an account if you are a new user, or to sign into your existing account. Auth0 supports the use of Google for log in as well. Once completed, you will be redirected back to the landing page. If you'd like to log out of your account, select the yellow "Log Out" button.
1. **Contact:** Clicking on the Contact button will open up a new window with a contact form. You will need to include your name, email and the message you would like to send. A member of the development team will get back to you via the email address you provide on the form. **(This feature has a known bug and any contact forms sent are not received by our team.)** 

&nbsp;

## Roulette
The Roulette feature allows you to spin an interactive wheel loaded with different categories of experiences. To use this feature, you will:
1. **Select Location:** Using the location bar, begin typing the city you would like the experience to be located in. You will see an option to autofill the location as you type. (This functionality is not yet available and is currently limited to a drop-down menu of cities in Washington State). 
2. **Spin the Wheel:** Hit the yellow "Screw that Review" button to spin the wheel for a category. If you'd prefer another category, you can use the same button to continue to spin the wheel. 
3. **Get your Experience:** To see your experience, hit the yellow "Get my Result" button. You will be redirected to the Experience Result page. 

&nbsp;

## Search
The Search feature allows you to generate a new experiences using a small set of features for a more customized experience. To use this feature, you will:
1. **Enter Keyword:** You can enter a keyword like "hiking" or "coffee" if you would like a more specific type of experience. You can leave this bar blank if you wish. 
1. **Select Location:** Using the location bar, begin typing the city you would like the experience to be located in. You will see an option to autofill the location as you type. (This functionality is not yet available and is currently limited to a drop-down menu of cities in Washington State). 
1. **Select Price Level:** You have the option to choose how expensive you want the experience to be. One dollar sign is the least expensive and four dollar signs are the most expensive experiences. 
1. **Select Search Radius:** You can choose to limit your experience to 5, 10, 15 or 20 miles from the city you have selected for your experience. If you do not select a radius, a result will be returned from anywhere within the bounds of the city you have chosen. 
1. **Get your Experience:** To see your experience, hit the yellow "Screw that Review" button. You will be redirected to the experience result page.

&nbsp;

## Experience Result
After using either the Search or Roulette features, you will be directed to a page displaying your experience result. On this page, you will see information about your experience including:
- An image of the experience
- A description of the experience **(This feature is currently in development and are not yet available!)** 
- The hours of the experience **(This feature is currently in development and are not yet available!)**
- The phone, website, tags and price level
- An interactive Google Maps widget and "Get Directions" button **(These two features are currently in development and are not yet available!)** 

&nbsp;

If you would like to find a different experience, using the "Back" button will redirect you back to either Search or Roulette. **(This feature is currently in development and is not yet available!)**. The experience you have viewed will be available under the Account page's viewing history if you wish to return to it at a later point. 

&nbsp;

## About Page
This page is a brief overview of this application that was developed as part of CSE 403: Software Engineering at the University of Washington. You can meet the team of developers that worked on the application and see what our roles were in the team!

&nbsp;

## Account Page
**This page is still under development and the features that are described here are not yet available!**   

The Account page allows you to view and manage your profile. It will display your profile picture, name, username and email address. The yellow "Edit Profile" button will allow you to edit the content of the profile through Auth0's secure user management system. On the right-hand side of the page, you will see a pane with your recent viewing history for experience results. You can click on each experience to be redirected to the experience result page if you'd like to see more information about that experience. 

&nbsp;

# Report a Bug
If you encounter a bug, we want to hear from you! To submit a bug report, you can visit this application's [GitHub Issues](https://github.com/mackenzieleach/screwthereview/issues). To open a new issue, select the green `New issue` button located on the right-hand side of the page. The issue has a template that will indicate the exact information that is needed in the bug report. If more information is needed, a maintainer of the repository will respond to the GitHub Issue and ask for more information. 

&nbsp;

# Known Bugs
For a complete list of the known bugs for Screw the Review, please visit this repository's [GitHub Issues](https://github.com/mackenzieleach/screwthereview/issues).

&nbsp;