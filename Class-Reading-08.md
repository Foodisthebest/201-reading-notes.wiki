# Readings: System Log Analysis, Registry, Control Panel

Below you will find some reading materials and some additional resources that support today’s topic and the upcoming lecture.

Review the Submission Instructions for guidance on completing and submitting this assignment.

**Reading**

[Windows Registry Demystified](https://www.howtogeek.com/370022/windows-registry-demystified-what-you-can-do-with-it/)

What is the Windows Registry, and what does it store?

-The registry is a collection of several databases that contain system wide settings that apply to all user accounts on the computer. Upon signing into Windows, settings from these files are loaded into memory. Launched programs check the registry to find configuration settings; when you change a program's settings, the settings in the registry are changed as well.

What are the two types of registry settings stored for each Windows user account?

-_Default settings_ and _User Settings_. Both groups of settings are found in what's called a _hive_, simply because one of the developers of Windows hated bees.

* _Default Settings_ are found in the HKEY_LOCAL_MACHINE\SOFTWARE hive. These settings apply to **all users of the computer**.
* _User Settings_ are found in the HKEY_CURRENT_USER hive. These settings apply only to the **user that is currently using the computer**.


What are “registry hacks” and why might someone want to use them?


What are some common tasks you can perform by editing the Windows Registry?


Imagine you’re explaining the concept of the Windows Registry to someone who has never used a computer before. How would you make this explanation culturally relevant and relatable to their life experiences or background?


## Bookmark and Review

[Article - How to use Windows Event Viewer](https://www.faqforge.com/windows/windows-10/what-is-event-viewer-and-how-to-use-it-in-windows-10/)