<div align="center">
  
# **Software Requirements Specification**

*for*

**JU Medical Center Management System**

Prepared by:

**Subarna Saha (Roll: 349)**  
**Hasan Al Mamun (Roll: 399)**  
**Fatima Binte Aziz (Roll: 367)**  
**Sudipta Singha (Roll: 408)**
**Shabrina Akter Shahana (Roll: 2147)**  
**Saud Al Nahian (Roll: 2149)**   

**Department of Computer Science and Engineering**  
**Jahangirnagar University, Savar, Dhaka**

August 31, 2023

</div>

# 1 Introduction

# 2 Overall Description

## 2.2 User Classes and Characteristics
### 2.2.1 Administrator
Responsible for overall system management, including user management, configuration, and supervising operations.
#### Characteristics:
- **Role**: System supervisor
- **Technical Expertise**: High; familiar with system configuration and management tasks.
- **Tasks**: Account authentication, user management, system maintenance, access control.
- **Special Needs**: Requires a thorough and secure dashboard to monitor system functions.

### 2.2.2 Doctor
Use the system to manage patient records, write prescriptions, and view medical histories.
#### Characteristics:
- **Role**: The primary healthcare providers within the system.
- **Technical Expertise**: Moderate to high; familiar with electronic health records and medical software.
- **Tasks**: Access and update patient records, prescribe medications and tests, schedule and manage appointments.
- **Special Needs**: Requires quick access to patient histories and decision-support tools.

### 2.2.3 Laboratory Technician
Enter, organize, and maintain lab results, as well as reschedule test appointments.
#### Characteristics:
- **Role**: Employee who manages lab tests and test appointments.
- **Technical Expertise**: Moderate; experienced with lab management software.
- **Tasks**: Input test reports, manage lab workflows, schedule test appointments.

### 2.2.4 Store Manager
Manage and dispense medications according to prescriptions and handle inventory.
#### Characteristics:
- **Role**: Employee who is in charge of the medical store.
- **Technical Expertise**: Moderate; knowledgeable in prescription management and inventory control.
- **Tasks**: Dispense medications, manage and update inventory.
- **Special Needs**: Needs accurate and up-to-date prescription data and inventory tracking.

### 2.2.5 Patient
Access their medical records, schedule appointments, and receive notifications or updates.
#### Characteristics:
- **Role**: Individuals receiving medical care within the system.
- **Technical Expertise**: Varies; Some people might not have much technological experience.
- **Tasks**: Schedule appointments, view medical records, collect prescriptions and test reports, receive notifications.
- **Special Needs**: Requires a simple, accessible interface with clear instructions and support.

## 2.4 Constraints
### 2.4.1 Technical Constraints
- Utilization of role-based access control (RBAC) to restrict access to confidential data according to user roles.
- Customizing the system to handle a high number of concurrent users without performance degradation.
- Designing a user-friendly interface that is intuitive for patients and healthcare professionals.

### 2.4.2 Time Constraints
- Having low latency, particularly for critical tasks such as patient record retrieval.
- Maintaining high availability, ensuring it is operational and accessible at all times, with minimal downtime.

### 2.4.3 Security Constraints
- Complying with all the laws and regulations to ensure security and confidentiality of patient data.
- Ensuring all input data is validated and sanitized to prevent SQL injection, cross-site scripting (XSS), and other injection attacks.
- Implementation of secure session management practices, including timeouts and invalidation after inactivity.


