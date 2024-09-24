### 3.1.9 Schedule Appointment for Doctors and Lab Tests

As a **patient**, I want to schedule an appointment with a doctor or for a lab test, so that I can receive medical consultation or lab services at a convenient time.

**Confirmation:**

<u>***Success:***</u>

- If the patient clicks "Make Appointment," the system will display available doctors and their time slots, as well as available lab tests and their respective time slots.
- The system will allow the patient to:
  - Select a doctor and an available time for consultation.
  - Or, choose a lab test and an available time for the procedure.
  - Confirm the selected appointment (either for a doctor or lab test).
- If the patient selects a time slot, the system will send a confirmation message via email or SMS with the appointment details (for both doctor and lab test appointments).
- The system will update the doctor's or lab's schedule and prevent overlapping appointments.
<u>***Failure:***</u>

- If the patient tries to schedule an appointment but all available time slots are already booked, the system will display a message: "No available time slots. Please choose another doctor, lab test, or date."
- If the patient selects an invalid time (e.g., outside of the doctor’s working hours or lab operation hours), the system will show an error message: "Invalid time selection. Please select a valid time slot."
- If there is a system issue preventing the appointment from being saved, the system will notify the patient with an error message: "Appointment could not be scheduled due to a system error. Please try again later."
- If the patient enters incomplete or invalid personal details (e.g., missing contact information), the system will prompt them to correct the information before proceeding.
- If there is a network issue, the system will notify the patient that the process could not be completed, and the appointment will not be saved. The patient can then retry once the issue is resolved.
