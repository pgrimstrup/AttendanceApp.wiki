# Welcome

Welcome to the AttendanceApp wiki! 

If you haven't already read the readme.md file in the project, then I suggest you do that first. This page is simply for anybody that is looking at this project and wanting to run the application for themselves.

# First Things First

The AttendanceApp is a simple C# Blazor app written using C# 14 and .NET 10 (in preview at the time of writing) that I am using as a 'portfolio' application. It is used to demonstrate my coding style, basic project structure and solution architecture patterns that I generally follow.

I am expecting that anyone perusing this project is competent in software development and uses a version of Visual Studio that supports C# 14 and .NET 10 preview. I won't be providing step-by-step instructions, just a general overview.

# Solution to the Problem Statement

In New Zealand, people holding a B-endorsement on their firearms license are allowed to own, possess and use pistols in order to participate in a pistol shooting sport. They have a legal obligation to attend a minimum of 12 pistol shooting events per year. The Rifle Rod and Gun Club is a multi-discipline club, offering Archery, Rifle and Pistol shooting events. RRGC uses a swipe card system to operate the main gate and also to register attendance on a pistol shooting range. However, pistol shooting ranges are sometimes used for non-pistol events. 

This application allows club administrators to specify which events in the club calendar are pistol shooting events, and to reconcile the swipe card system and membership database with attendance at those events. The system should also take into consideration when club members participate in matches at other clubs (away events) as well as when they forget to swipe their card into or onto the range. The system should also allow an administrator to strike participation of an event if the administrator believes they did not actually attend (such as spending only 2 minutes between entry/exit swipes).

This data should be editable by club administrators. Club members should be able to access their own information. The application must be secure. 

# Getting up and running

1. Download the code and open in Visual Studio. 
2. Ensure that `AttendanceBlazor` is set as your startup project.
3. Check `appsettings.Development.json` in that project and change the connection `DefaultConnection` connection string to your desired target database. This will be created if it does not yet exist.
4. Run the App. The database will be created if needed, and the schema created.
5. The App will download the iCalendar for Rifle Rod and Gun Club (https://rrgc.nz) which is hosted on TeamUp. This is a publicly available calendar.

You should now see a home page that contains 4 lists with an info-box under each saying 'no data'. The Match Calendar page should show all of the pistol shooting matches for RRGC. More on that later.

You should now upload the two sample files included in this repository under the SampleData folder.
1. Upload the `Sporty Import (Sample Data).csv` file using the `Upload Sporty` page.
2. Upload the `EntraPass Import (Sample Data).csv` file using the `Upload EntraPass` page. At some point I will combine these and simply auto-detect which file is being uploaded.

Returning to the home page you should now have a single entry under the ISSF column for PNZ # 12345. That's the sample user, me.

# Modifying the Match Calendar

Because of the way the club uses TeamUp, the iCalendar doesn't provide all of the information we need to allow us to determine the number of qualifying matches a person has attended over the year. The club runs all sorts of matches, from Archery, Rifle to Pistol as well as bookings made by various external organizations. 

So this app allows you to specify which recurring matches actually are qualifying matches. Simply select 'Pistol Match' for any ISSF, IPSC, Multigun, Antique Arms (or RAA) and Service Pistol matches (use the filter thingy). This will set up the calendar with a bunch of green days. Select 'Range Closed' for the 'ALL RANGES CLOSED' event (Christmas Day) and 25th December will show as a yellow day.

From the Match Calendar, you can also untick the checkbox associated with any green day. This indicates that the matches are cancelled, or the range is closed for the day. Useful for when a closed day does not show up in the calendar. 

Every green day is a qualifying day. Returning to the home page, you should now see the sample user has a number of matches linked to him. Clicking the link to go through to the Attendance Details page, will show which match days were actually counted as a qualifying day. 

# Attendance Details

In the Attendance Details page, you have the option to do the following:
* Exclude an attendance from counting as qualifying - this allows an Admin to exclude an attendance when the club member arrives and quickly exits (did not participate in the match). 
* Include an attendance as counting as qualifying - this allows an Admin to include an attendance for a club member if they arrived on a day when a match was taking place but did not swipe their access card on the range (they forgot). It can also be used if a club member entered and exited the range as a passenger in a car and did not swipe their card (this is against the club rules as we need to know who is on the range at all times).
* Add an Away Match - this allows the Admin to register a club member's attendance at another club event, such as when regional or national competitions are being held. The club member must provide evidence of their attendance (for example, using the Pistol NZ Shooter's Diary). Each day attended at an Away Match counts as a qualifying event.
* Delete an Away Match - this allows an Admin to delete a previously added Away Match.

The All Activity list shows all swipe card activity for the year. This is just to show the club member how we came to the overall Attendance list.

# Summary

So that's about it. A basic Attendance tracking app for RRGC, which uses Sporty as a Member Database/CRM and EntraPass for swipe card access through the gates and onto ranges. A very specific use case, but I think this app could be extended for other Pistol Shooting Clubs.

# To Do List

1. Security - add Admin, Member and Public security levels. Admin and Member login using 2FA (confirm by code sent to email or SMS).
2. Home Page - this will be Public as there is no identifying information on there, and it shows an aggregate of attendance counts.
3. Match Calendar - lock down the editing to Admin only. Otherwise the Match Calendar page can be public.
4. Attendance Details - lock down to Member or Admin. Admin has full access. Member can see only their own details, no editing.
5. Club Member Search - search screen to allow club administrator to quickly find the firearms licensing details for any user/card number/PNZ number/FAL number.
6. Club Member Issues - page displaying any issues related to data consistency and cleanliness. This can be used to update the source systems and improve accuracy and correctness.