# Product Requirements Document (PRD)

# Project Title
Campus Mobile Network Coverage Monitoring and Reporting System
# App Name
SignalSpot

## 1. Project Overview

This project is about the poor network connection students experience around Babcock University. Many students use networks like MTN, Airtel and Glo, but sometimes the connection is very slow or there is no signal at all.
As a student, I have experienced this problem myself, and I have seen how frustrating it can be, especially when trying to communicate with other people or complete important academic tasks.
The aim of this project is to develop a platform where students can report places on campus with poor network connection. This will help other students know which areas have network problems and give us a better understanding of how serious the issue is.

## 2. Problem Statement

Poor network connection is a problem that affects students at Babcock University. Students who use MTN, Airtel and Glo sometimes experience slow internet, unstable connections or complete loss of network signal.
This can make it difficult to carry out everyday activities such as communicating with friends, accessing online learning materials, sending files and submitting assignments. It can also affect group work when students are unable to communicate or share important information on time.
Another issue is that students may not know which areas of the campus have better network reception. As a result, they sometimes have to move around in search of a place where their network works properly.
There is a need for a system that allows students to report areas with poor network coverage.

## 3. Background and Context

Mobile phones and internet access have become important parts of student life. Students depend on them for communication, research, online learning, accessing academic platforms and completing assignments.
At Babcock University, students commonly use mobile network providers such as MTN, Airtel and Glo. However, network performance can vary depending on the location and network provider being used.
From personal experience as a student, this poor network has personally dealt with me. From making joining online classes on th comfort of my room impossible, to making me miss important information due to newtwork
## 4. Research and Investigation
From the summary of what we've done, we have discovered that poor network connectivity at Babcock University stems primarily from heavy user congestion, thick building structures blocking signals, and limited tower capacity around the Ilishan-Remo campus.

## 4.5 User Interviews
### Preliminary Observations
From my personal experience and informal conversations with other students, I have noticed that network connectivity varies among students and network providers.
Glo appears to provide a more reliable connection based on the experiences I have observed, while MTN is more commonly used but still has its own network problems. Airtel users seem to have more complaints about poor connectivity.
I have also noticed that network problems are particularly frustrating in the hostels. However, I cannot say that one particular hostel is always worse than another, as there seem to be both good and bad network spots within different hostels. Some students from Queen Esther Hall have also expressed concerns about their network experience.
These observations are based on personal experience and informal discussions, and further research is needed to confirm how widespread these problems are.

### Formal interviews
We interviewed 6 people in number. Two where Airtel users, 2 MTN users and 2 GLO. All in different Hostels. They all had complaints of network. The Airtel users especially. Some saying they couuldn't even use network in their room. Depending on the hostel , some reported the provided wifi connection ("TCCDR Student"), unreliable or as some described it "Trash". This report came from students in Neal-Wilson and Emerald Hall. 
Those in Winslow hall complained less about the provided wifi. Some said the location specific to your hall or room. Some believed it was asscociated with only your hall, but one answer was common among all, this issues affected the academic lives of students.

## 5. Proposed Solution
The proposed solution is a Campus Mobile Network Coverage Monitoring and Reporting System. It will be a platform where students can report areas around Babcock University where they experience poor mobile network connection.
Students will be able to select their network provider, identify the location where they experienced the problem and describe the type of network issue they faced. Other students will be able to view these reports and get an idea of which areas may have poor network coverage.
The system will help students share their experiences and make it easier to identify locations where network problems occur frequently. It will also provide useful information about the network experiences of students across different parts of the campus.
## 6. Product Features and Requirements
The system should have the following features:

### 6.1 Student Reporting
Students should be able to submit reports about poor network connection. They should provide the network provider they use, the location where they experienced the problem and the type of issue.

### 6.2 Location Identification
Students should be able to identify the area where they experienced network problems. Locations could include hostels, lecture halls and other places around the campus.

### 6.3 View Network Reports
Students should be able to view reports submitted by other students. This will help them know which areas have been reported to have poor network connection.

### 6.4 Network Provider Selection
Students should be able to select their network provider, such as MTN, Airtel or Glo, when submitting a report.

### 6.5 Report Updates
Students should be able to see when a report was submitted so they can judge how recent the information is.

### 6.6 Functional Requirements

The system should be able to perform the following functions:

- Allow students to submit reports about poor network connection.
- Allow students to select their network provider (MTN, Airtel or Glo).
- Allow students to specify the location where they experienced network problems.
- Allow students to describe the type of network issue they experienced.
- Allow students to view reports submitted by other students.
- Display the date each report was submitted.

### 6.7 Non-Functional Requirements

The system should also meet the following requirements:

- **Usability:** The platform should be simple and easy for students to use.
- **Performance:** The system should load pages and display reports without unnecessary delays.
- **Reliability:** The system should store submitted reports correctly and avoid losing information.
- **Security:** Students' personal information should be protected.
- **Availability:** Students should be able to access the platform whenever they need it, subject to service availability.
- **Scalability:** The system should be able to handle more students and reports as usage increases.

### 6.8 MoSCoW Prioritisation

MoSCoW prioritisation helps us decide which features are most important and which ones can be added later. It divides the features into four categories: Must Have, Should Have, Could Have and Won't Have.

**Must Have**
- Students must be able to report poor network connections.
- Students must be able to select their network provider (MTN, Airtel or Glo).
- Students must be able to state where they experienced the problem.
- Students must be able to view reports submitted by other students.

**Should Have**
- Reports should display the date they were submitted.
- Students should be able to describe the type of network problem they experienced.
- The platform should be easy to navigate and understand.

**Could Have**
- Students could be able to filter reports by network provider.
- Students could be able to see which areas have the most network complaints.
- Students could be able to add more details to their reports in the future.

**Won't Have (For Now)**
- A live network speed test.
- Direct integration with MTN, Airtel or Glo.
- A feature that automatically detects a student's network connection.

These features are not part of the first version of SignalSpot, but they may be considered for future updates.

## 7. MVP (First Version)
For the first version of this project, we want to focus on the basic features that will make the system useful to students.
Students should be able to submit reports when they experience poor network connection. They should be able to select their network provider, state the location where the problem occurred and describe the issue they experienced.
Other students should also be able to view these reports so they can know which areas have been reported to have network problems.
We will also include the date each report was submitted so students can tell how recent the information is.
These features will be enough to get the system started. More features can be added later based on feedback from students and how well the system works.

## 8. Risks and Future Improvements
### 8.1 Possible Risks

One possible problem is that students may not report their network experiences regularly. If only a few students use the platform, the reports may not give a clear picture of network conditions around the campus.
Another issue is that some reports may not be accurate. Network connection can differ depending on the student's location, phone, time of day and network provider.
There is also the possibility of students submitting false or repeated reports, which could affect the reliability of the information.

### 8.2 Future Improvements
In the future, we could add a map showing areas where students have reported network problems. This would make it easier to identify affected locations.
We could also introduce a feature that allows students to rate their network experience and compare the experiences of different network providers.
Another possible improvement is to include more detailed reports based on the time of day. This could help students understand whether network problems happen more often at certain times.
More features could be added later based on feedback from students and how the platform is used.
