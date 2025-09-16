<img src="https://github.com/lypitech/area/blob/main/md/assets/AREA_1024.png" width=72 alt="Logo of the application"/>

# DEV-500 ‒ `AREA` ‒ Wiki

[Overview](#project)\
[Stack presentation](#installation)\
[Development standards](#dev-standards)
- [Commit convention](#dev-standards/commit-convention)
- [Pull request convention](#dev-standards/pr-convention)
- [Branch protection](#dev-standards/branch-protection)

[Installation](#installation)\
[Usage](#usage)\
[Team](#team)

---

The goal of this project is to discover, as a whole, the software platform that you have chosen
through the creation of a business application.

To do this, you must implement a software suite that functions similar to that of
[IFTTT](https://ifttt.com/) and/or [Zapier](https://zapier.com/).

This software suite will be broken into three parts:
- An **application server** to implement all the features listed below
  *(see [Features](#project-features))*
- A **web client** to use the application from your browser by querying the **application server**
- A **mobile client** to use the application from your phone by querying the **application server**

The purpose of the application being to interconnect **services** between them (Outlook, Google, 
OneDrive, X (formerly Twitter), etc).

<ins>AREA example (Action/REAction):</ins>
- Gmail / Microsoft OneDrive
  - **Action:** A received email containing an attachment
  - **REAction:** The attachment is stored in a directory in OneDrive
- GitHub / Microsoft Teams
  - **Action:** An issue is created on a Git (GitHub) repository
  - **REAction:** A message is sent on Microsoft Teams

<a name="project-features"></a>
### Features

The application will offer the following functionalities:
- The user registers on the application in order to obtain an account
- The registered user then confirms their enrollment on the application before being able to use it
  (see Authentication/Identification)
- The application then asks the authenticated user to subscribe to **Services**
- Each **service** offers the following components:
  - type **Action**
  - type **REAction**
- The authenticated user composes **AREA** by interconnecting an **Action** to a **REAction**
  previously configured *(see [Overview](#project-overview))*
- The application triggers **AREA** automatically thanks to **hooks**