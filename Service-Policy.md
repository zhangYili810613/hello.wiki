---
title: "LINE GAME Service Policy"
---

# Document Info

### About This Document

This document outlines and explains the general policies for the LINE GAME publishing service. Please direct any questions regarding the information found in this document to the LINE representative for your game.



### Document History

| Version | Date              | History                                  |
| :-----: | :---------------- | ---------------------------------------- |
|  1.0.0  | July 19, 2012     | First edition                            |
|  1.1.0  | February 15, 2012 | Made changes to  URLs, etc.              |
|  1.1.1  | May 30, 2012      | Added requirements  for storage period of game logs, etc. |
|  1.1.2  | May 30, 2012      | Added details  related to LINE Review BVT, etc. |
|  3.0.0  | October 22, 2014  | Changed overall  format and added details for the Offline Mode, Operations Policy, Guidelines,  etc. |
|  3.0.1  | April 10, 2015    | Added details  regarding the Offline Mode |
|  3.1.0  | October  1, 2015  | Added details on 3rd  Party Login feature. |
|  4.0.0  | August 23, 2016   | Deleted the  contents about the login policy and some parts and moved to another document,  did some minor corrections. |



# Service Policy Operations

1. Purpose of the Policy

    The LINE GAME Service Policy (“Policy”) serves to explain thedetails of situations that may arise when a LINE Game Partner Company("Partner Company") releases a LINE Game Service, or during the daily operations thereof.

2. Policy Efficacy and Revision

    The Policy may be changed under certain circumstances. If a situation bearing sufficient reason for changing the Policy should arise, then LINECorporation must relay the date the changes will become effective as well as the reason for the revision to Partner Companies. Partner Companies must follow the regulations set forth in the Policy. If a Partner Company can provide justifiable cause, they may set up special conditions and exemptions with the approval of LINE Corporation. If a serious violation of the Policy or fatal error occurs that causes damage to LINE Corporation, service for the offending app may be cancelled without notifying Partner Companies.

3. Definition of Terms

   - **Partner Company**: The development company providing service for their game through LINE Authorization
   - **Publisher**: A company that has a contractual responsibility to Users of the service to manage the game service. A company that enter into a User Agreement for a game service with Users of the service.
   - **GDC**: LINE Game Developer Center. Provides the SDK, Policy, and Guidelines necessary for developing the app service linked with LINE Games.
   - **LINE GAME Platform**: The platform provided for apps using the LINE GAME Service. 3rd Party Platform: Platforms other than LINE that providing social functions (Google, Facebook, NAVER, etc.)
   - **LINE QA**: QA implemented by LINE Corporation.
   - **BVT**: Build Verification. Used to verify that the game is capable of being released through LINE GAME. Does not guarantee quality of game content.
   - **TC**: Test Case



# LINE GAME Service Development

1.    Login Functions and Guest Login

      Please implement Login Functions and Guest Login in accordance with the LINE GAME Login Guide and the SDK guides. Please [see all necessaries](https://gdc.game.line.me/games/documents/guide/policy) from GDC Documents.

2.    LINE-Integrated Functions
         Please implement LINE-integrated functions in accordance with the SDK guides.
         Please [see all necessaries](https://gdc.game.line.me/games/documents/guide/policy) from GDC Documents.

      -    LINE Profile

             When displaying LINE profiles of persons other than a user's LINE friends, please display in one of the two ways listed below.

           - Mask part of the LINE profile and swap the microprofile image fora different image.
           - If users' LINE profile and/or microprofile image will be madepublically viewable, first ask users for confirmation that it is acceptable todo so.

      -    Friend Lists

             There are no requirements for how friend lists and rankings can be displayed, but we recommend showing around 50 people at once and splitting the display across multiple pages for ease of use.

      -    Messages

             Please follow the instructions in LINE function > LG_message_ServiceGuide. Please [see all necessaries](https://gdc.game.line.me/games/documents/guide/policy) from GDC Documents.

      -    Timeline

             Please follow the instructions in LINE function > LG_timeline_ServiceGuide.  Please [see all necessaries](https://gdc.game.line.me/games/documents/guide/policy) from GDC Documents.

      Furthermore, if a Partner Companythat is also a Publisher will be using LINE-integrated functions, please follow [the LINE User Data Policy](https://terms2.line.me/LINE_Developers_user_data_policy)  in addition to the provisions listed above.

3.       Design Guidelines
         Please implement the game app icon, splash screen, welcome screen, etc. in accordance with the design guidelines. 

      >  Please [see all design guide and materials](https://gdc.game.line.me/games/documents/guide/policy) from GDC Documents.

# LINE Review

1.    Build Verification Test
      - When a build of the game has passed the Partner Company’sinternal QA test and is about to be submitted for registration with the AppStore and/or Google Play, LINE Corporation performs a test known as the BuildVerification Test (“BVT”).
      - All of the following requirements must be met in order for LINECorporation to perform the BVT.
           - All functionality that the developer plans to include when the game is released has been implemented.
           - All bugs discovered in the Partner Company’s internal QA test have been fixed.
           - The app scored 90% or higher on the BVT Checklist provided by LINECorporation and meets the standards laid out by LINE Corporation.
           - Test Case(s) (“TC”) conducted by the Partner Company were also delivered


2.    Security Check
      - In the event that problems are discovered in the securitycheck conducted by LINE Corporation, please actively work to correct those problems. 
      - If the Partner Company will be providing and maintaining servers for the game service, please handle it as described below.
           - Partner companies must conduct server and network security checks based on the security guidelines provided by LINE Corporation and provide LINECorporation the Security Check Report once the checks are complete.
           - Security Check Reports must be written by external security companies through outsourcing or internally within the partner companies' security department. 


3.    Handling Abuse
      - If game is published by LINE corporation, we recommend thatyou save a log of actions performed by users in-game as a countermeasureagainst abuse.
           - Balance of play tickets (hearts, etc.)
           - Balance of items and record of their use
           - Score and stage information (only for games that have scores andstages)
           - Other data judged to negatively impactgame operations should it be abused.
      - In the event that LINE Corporation requests log data following acase of game abuse, please provide the requested information without delay.



# Operations Policy

1.    Game Releases

      Provide LINE Corporation with the development projects proposal for games that include the use of LINE social features before the game is released.


2.    Responsibility to Provide KPI Information

      Please provide KPI information to LINE Corporation using one orall the methods below, as requested by LINE Corporation.

      - Follow the technical guides provided by LINE Corporation andprovide game KPI information to the game KPI management system managed byLINE Corporation.
      - Partner Companies should provide viewing rights to LINECorporation for any game KPI information systems they manage internally.

      Please consult with LINE Corporation and confirm which game KPI information will be shared.

3.    LINE GAME SDK
      - Before the release of the game, when the build for LINE QAimplementation is delivered, Partner Companies must introduce the latest versionof the LINE Game SDK.
      - If the LINE Game SDK is updated after the release of the game, Partner Companies might have to introduce it again and follow the instructions given by the LINE Game Business Department.


4.    Guidelines for Marketing and Advertising Activities
      - The use of in-game banners or other ads used to direct users toother apps or link with any service other than LINE without prior writtenpermission from LINE Corporation is strictly prohibited.
      - Any actions such as running in-game ads for a rewards campaignthat requires the user to register with another game or service in order toreceive in-game items or currencies without prior written permission from LINECorporation is strictly prohibited.
      - Directing users to the app review section of App Store or Google Play is allowed. However, we recommend that you remove this 5. Operations Policy 11 functionality when the app is being reviewed by the store in question.


5.    Events
      - The Partner Company must share information regarding events heldfor LINE GAME apps with the LINE GAME Business Department with the necessarytime in advance for relevant preparations
      - Customers must be notified of the details and their permissionobtained if the event involves customers’ personal information.
      - The Partner Company must consult with LINE Corporation prior to creating affiliations with any other company.

6.    CS

         If a Partner Company has a contractual obligation to conduct CS, it
         must be conducted as below.

      - Partner companies must provide support to all pertinent in-game CSinquiries.
      - For customer support operations, purchase and gift history must be saved onto the game server.


7.    Reporting issues and maintenance

      If a Partner Company is also the publisher, issues and maintenance must be
      reported as below.

      - Maintenance details and schedule must be provided to LINECorporation before they are conducted. In case of emergencies, the reportingcan be done after the emergency maintenance is conducted.
      - All users must be informed on all maintenances.
      - All issues must be reported to LINE Corporation, including an explanation on the issue and the measures to fix it. 

8.    Development of New Features and Services
      - Please consult with LINE Corporation and follow any instructionsgiven when developing new functions or services.
      - In regard to random item purchase (like the Gacha feature), pleaseconsult with LINE Corporation beforehand in the event of implementing newpurchase models or systems.



# Guidelines

Please strictly adhere to thebelow guidelines and policies. 

1. Act on Settlement of Funds Guidelines

   All games offering service in Japan must uphold the Japanese government’s Act on Settlement of Funds. The game cannot be launched in Japan if the app does not strictly abide by the laws set forth in this Act. For the Payment and Settlement Guidelines, please go to GDC > Documents > Policy & Guide > Fund Settlement Act Guidelines.

2. Operations Policy for Sale of Random Items



 This policy was created to provide appropriate information regarding the requirements and details of paid “Gacha” items. When releasing a service in Japan, developers must strictly abide by this policy and display it to users, and must understand that they cannot launch their game in Japan without abiding by this policy. For details,please refer to the instructions provided by the LINE Corporation.
