# 🗺️ Features & Flow Breakdown

---

## ✅ 1. User Intake Form

- **Form Fields**: Name, DOB, Address, Email, Visa type, etc.
- On submission:
  - Creates an `Applicant` record.
  - Finds the nearest ASC (Application Support Center) using a `LocationService`.

  ```java
    public ASC findNearest(String zipCode) {
    // some geo-distance logic to choose the closest center
   }


## 📬 2. Email the Appointment
After finding the nearest ASC, send the appointment details to the applicant.

    emailService.sendAppointmentDetails(user.getEmail(), appointmentDetails);


## 🔁 3. ascUser Queue
- **Endpoint**: `/api/appointments/upcoming`
- **Statuses**: `SCHEDULED`, `ATTENDED`
- **Frontend**: Queue table with search, filters, and status toggling.


## 🔍 4. backgroundCheckUser Queue

- **Endpoint**: `/api/background-check/pending`
- **Statuses**: `ATTENDED`, `IN_REVIEW`, `APPROVED`, `DENIED`
- **UI Features**:
  - Add internal notes
  - Approve / Deny applicants

## 🔐 5. Spring Security

Uses **JWT Authentication** + **Role-Based Authorization**.

**Example secured endpoint:**

 
` @PreAuthorize("hasRole('ASC_USER')")`
 `@GetMapping("/appointments/upcoming")`


## 🧾 Entities

- **User**: `id`, `email`, `password`, `role`
- **Applicant**: `userId`, `intakeData`, `status`
- **Appointment**: `datetime`, `ascLocation`, `applicantId`
- **ASC**: `locationName`, `address`, `coordinates`
- **BackgroundCheck**: `applicantId`, `notes`, `status`


## 📦 Docker Compose

    ```yaml
     services:
      mysql:
      image: mysql:8
      ports: ["3306:3306"]
      env_file:
        - .env

    backend:
      build: ./backend
      ports: ["8080:8080"]
      depends_on:
        - mysql

    frontend:
      build: ./frontend
      ports: ["3000:3000"]


## 🌟 Bonus Ideas

- ✅ Email reminders 24h before appointment (Scheduled job)
- ✅ Admin role can temporarily switch into ascUser mode
- ✅ CSV export of appointment logs
- ✅ Audit logging (who approved what and when)
- ✅ Google Maps API for map-based ASC selection
- ✅ Accessibility enhancements for intake form


## ✅ First Steps
- Set up MySQL with Docker Compose.
- Scaffold User, Applicant, ASC, Appointment models in Spring Boot.
- Implement registration and login with JWT authentication.
- Build the intake form in React.
- Wire up form submission to backend and generate appointment.
- Send confirmation email with appointment details.