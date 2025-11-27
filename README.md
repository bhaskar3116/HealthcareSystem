# Healthcare System

## Overview

The Healthcare System is a comprehensive web application built with Spring Boot that facilitates appointment management, patient-doctor interactions, and administrative oversight in a healthcare environment. It provides separate dashboards for patients, doctors, and management staff, enabling efficient scheduling, viewing, and management of medical appointments.

## Features

- **Patient Management**: Patients can register, log in, view available doctors, book appointments, and manage their scheduled appointments.
- **Doctor Management**: Doctors can log in to view their appointments, manage their schedules, and interact with patient data.
- **Appointment Scheduling**: Users can book appointments with doctors, view appointment details, and cancel or reschedule as needed.
- **Management Dashboard**: Administrative staff can oversee all appointments, doctors, patients, and system operations.
- **User Authentication**: Secure login system with role-based access for patients, doctors, and management.
- **Database Integration**: Uses MySQL for persistent data storage with JPA for ORM.
- **Web Interface**: JSP-based views for a user-friendly web experience.

## Tech Stack

- **Backend**: Java 17, Spring Boot 3.3.4
- **Build Tool**: Maven
- **Database**: MySQL
- **ORM**: Spring Data JPA (Hibernate)
- **Web Framework**: Spring MVC
- **View Technology**: JSP with JSTL
- **Server**: Embedded Tomcat
- **Testing**: JUnit 5

## Prerequisites

Before running this application, ensure you have the following installed:

- Java 17 or higher
- Maven 3.6+
- MySQL 8.0+
- A web browser (for accessing the application)

## Installation

1. **Clone the Repository**:
   ```bash
   git clone <repository-url>
   cd HealthcareSystem
   ```

2. **Database Setup**:
   - Create a MySQL database named `healthcare_db`:
     ```sql
     CREATE DATABASE healthcare_db;
     ```
   - Update the database credentials in `src/main/resources/application.properties` if necessary:
     ```
     spring.datasource.username=your_username
     spring.datasource.password=your_password
     ```

3. **Build the Project**:
   ```bash
   mvn clean install
   ```

## Running the Application

1. **Start the Application**:
   ```bash
   mvn spring-boot:run
   ```
   Or run the generated WAR file:
   ```bash
   java -jar target/HealthcareSystem-1.0.0.war
   ```

2. **Access the Application**:
   Open your web browser and navigate to `http://localhost:8080`.

## Project Structure

```
HealthcareSystem/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/healthcare/
│   │   │       ├── HealthcareSystemApplication.java
│   │   │       ├── controller/
│   │   │       │   ├── AppointmentController.java
│   │   │       │   ├── DoctorDashboardController.java
│   │   │       │   └── HomeController.java
│   │   │       ├── model/
│   │   │       │   ├── Appointment.java
│   │   │       │   ├── Doctor.java
│   │   │       │   ├── Patient.java
│   │   │       │   └── Staff.java
│   │   │       └── repository/
│   │   │           ├── AppointmentRepository.java
│   │   │           ├── DoctorRepository.java
│   │   │           ├── PatientRepository.java
│   │   │           └── StaffRepository.java
│   │   ├── resources/
│   │   │   └── application.properties
│   │   └── webapp/
│   │       └── WEB-INF/
│   │           └── views/
│   │               ├── index.jsp
│   │               ├── loginSelection.jsp
│   │               ├── patientLogin.jsp
│   │               ├── doctorLogin.jsp
│   │               ├── managementLogin.jsp
│   │               ├── patientDashboard.jsp
│   │               ├── doctorDashboard.jsp
│   │               ├── mangamentdashboard.jsp
│   │               ├── bookAppointment.jsp
│   │               ├── viewAppointments.jsp
│   │               ├── patientAppointments.jsp
│   │               ├── doctorAppointments.jsp
│   │               ├── viewdoctors.jsp
│   │               └── footer.jsp
│   └── test/
│       └── java/
│           └── com/healthcare/
├── target/
├── pom.xml
└── README.md
```

## API Endpoints

- `GET /` - Home page
- `GET /loginSelection` - Login selection page
- `POST /patient/login` - Patient login
- `POST /doctor/login` - Doctor login
- `POST /management/login` - Management login
- `GET /patient/dashboard` - Patient dashboard
- `GET /doctor/dashboard` - Doctor dashboard
- `GET /management/dashboard` - Management dashboard
- `GET /bookAppointment` - Book appointment page
- `POST /bookAppointment` - Submit appointment booking
- `GET /viewAppointments` - View appointments
- `GET /viewDoctors` - View doctors

## Database Schema

The application uses the following main entities:

- **Patient**: Stores patient information
- **Doctor**: Stores doctor information
- **Staff**: Stores management staff information
- **Appointment**: Stores appointment details linking patients and doctors

## Contributing

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/AmazingFeature`).
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`).
4. Push to the branch (`git push origin feature/AmazingFeature`).
5. Open a Pull Request.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Screenshots

![alt text](SS/image-5.png)
![alt text](SS/image-6.png)
![alt text](SS/image-7.png)
![alt text](SS/image-8.png)
![alt text](SS/image.png)
![alt text](SS/image-1.png)
![alt text](SS/image-2.png)
![alt text](SS/image-3.png)
![alt text](SS/image-4.png)

## Support

For support or questions, please open an issue in the repository or contact the development team.
