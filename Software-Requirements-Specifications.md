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

# 3 Requirements
## 3.2 Non Functional Requirements

### 3.2.1 Security
- **Data Encryption**: Every sensitive patient data must be secured while it's at rest and while it's in transit (using TLS).
- **Authentication and Authorization**: To guarantee that only authorized users (such as administrators, doctors, lab-technicians, and patients) can access particular areas of the system, multi-factor authentication (MFA) and role-based access control (RBAC) must be implemented by the system.
- **Audit Trails**: For the sake of accountability and compliance with the law, the system must keep track of all access to and modifications made to patient records.

### 3.2.2 Performance
- **Response Time**: For routine tasks (such as collecting patient records and booking appointments), the system should respond to user inputs in less than two seconds.
- **Transaction Throughput**: Without noticeably degrading performance, the system should be able to manage at least 50 concurrent transactions (such as patient check-ins and record modifications).

### 3.2.3 Reliability
- **Uptime**: In order to guarantee availability during crucial operations, especially during emergencies, the system's uptime must be at least 99.9%.
- **Backup and Recovery**: Patients' data must be automatically backed up every day, and in the event of a breakdown, the system must be able to be restored in an hour.

### 3.2.4 Scalability
- **Horizontal Scalability**: To handle growing numbers of users or transactions, the system must be able to accommodate the addition of additional servers or cloud resources without requiring large code changes.
- **Database Scalability**: Over time, the database should be able to handle the increasing volume of patient records and medical data without experiencing any performance issues.

### 3.2.5 Usability
- **User Interface**: For various user roles (such as doctors, patients, and lab technicians), the system should have an intuitive, user-friendly interface that requires little training.
- **Accessibility**: To guarantee that people with impairments can use the system, it must adhere to accessibility standards (such as WCAG).

### 3.2.6 Interoperability
- **System Integration**: Using common protocols like HL7 or FHIR, the system should interface with other systems like laboratory software, pharmaceutical systems, and insurance providers with ease.
- **API Availability**: Provide safe APIs so that you can integrate with other healthcare systems and guarantee real-time data exchange.

### 3.2.7 Compliance
- **Regulatory Compliance**: Healthcare-related regulations like the *Digital Security Act, 2018* and *Bangladesh Medical and Dental Council Act, 2010* must be complied with by the system in order to safeguard patient privacy.
- **Legal Compliance**: Verify that the system complies with regional legislation regarding data exchange, insurance processing, and the maintenance of medical records.

### 3.2.8 Maintainability
- **Modular Architecture**: Modular systems enable quick updates or replacements of specific parts without impacting the system as a whole.
- **Code Documentation**: To make it simple for upcoming developers to comprehend and alter the system, all code needs to be thoroughly documented.

### 3.2.9 Data Integrity
- **Consistency Checks**: By preventing data loss or corruption and carrying out routine data consistency checks, the system must guarantee the integrity of medical records.

