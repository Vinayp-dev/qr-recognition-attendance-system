# QR Code Attendance System

A Java-based attendance application that uses QR codes and a webcam to record student attendance against a subject in a MySQL database.

## Features

- Capture a student's roll number through the application interface.
- Scan a subject QR code using a webcam.
- Decode the QR code to obtain the subject identifier.
- Validate the subject against the application's configured subjects.
- Submit the student and subject identifiers to a servlet.
- Persist attendance records in MySQL and provide success/error feedback.

## Main components

| Component | Responsibility |
|---|---|
| `AttendanceApp.java` | User interface and attendance workflow. |
| `QrScanner.java` | Webcam-based QR scanning. |
| `QrGenerator.java` | QR code generation. |
| `QrDecoder.java` | QR image decoding. |
| `MarkAttendanceServlet.java` | Server-side attendance persistence. |

## Database

The documented `attendance` table contains:

| Column | Purpose |
|---|---|
| `id` | Auto-increment primary key. |
| `student_id` | Student identifier. |
| `subject_id` | Subject identifier. |

## Requirements

- Java JDK
- MySQL
- A webcam
- A servlet container / compatible Java web runtime
- The QR and webcam libraries used by the source

## Setup

1. Clone the repository.
2. Create the MySQL database and the `attendance` table.
3. Configure the database connection used by `MarkAttendanceServlet.java`.
4. Ensure the required Java libraries and servlet runtime are available.
5. Build and deploy the application using the build configuration included in the repository.

The original project notes refer to a Gradle task named `runAttendanceApp`; check the Gradle files in your checkout to confirm the task is available.

## Usage

1. Launch the application.
2. Enter the student's roll number.
3. Scan the QR code for the relevant subject.
4. Review the attendance confirmation or error message.

## Scope

An academic project demonstrating QR-based identification, webcam integration, Java application components and database-backed attendance recording. It is not intended to replace a hardened institutional attendance platform without additional authentication and security controls.
