LandingPage
* If authenticated, redirected to CheckInView
* Otherwise, show the landing page with a button to login via DrChrono OAuth

DashboardView
* Accessed directly after logging in
* Shows all of todays appointments 
    * Each appointment must show patient name, appointment start/end time, and appointment status
        * If appointment status is ARRIVED
            * **Appointment must show how long the patient has been waiting, i.e, NOW - ARRIVED**
            * **Appointment must show a button to move the Appointment from ARRIVED to IN SESSION**
        * If appointment status is IN SESSION
            * **Appointment must show a button to move the Appointment from IN SESSION to COMPLETE**
    * TBD: Sort order (chronological? should completed appointments be shown separately?) 
    * The DashboardView must have a way for the user (doctor) to bring up the "Patient Check-In Kiosk" page, i.e, CheckInView

CheckInView
* By default, shows a blurb on patient self check-in and a form for a patient to locate their appointment
    * Form is based on first name and last name, both are required
* If no appointment is found, notify the user
* If an appointment is found:
    *  Show the appointment (patient name, appointment status, appointment start/end time) 
    *  Show a button to return to the patient check-in page
    * **Set an auto-timeout on this page, if there is no activity for 30 seconds return to the search form**
    * If the appointment is not in a status that is eligible for Check-In, notify the user
    * If the appointment is in a status eligible for Check-In, show a button to Check-In the user
        * This button brings the patient to the detail verification page, i.e, VerifyRecordView

VerifyRecordView
* **Set an auto-timeout on this page, if there is no activity for 30 seconds return to the search form**
* Loads the record of the patient checking in and displays it in a form for the patient to verify
* Fields available in the API (italic are included in the form): _date_of_birth_, doctor, _gender_, _address_, _cell_phone_, chart_id, _city_, custom_demographics, _email_, _emergency_contact_name_, _emergency_contact_phone_, _emergency_contact_relation_, _employer_, _employer_address_, _employer_city_, _employer_state_, _employer_zip_code_, _ethnicity_, _first_name_, _home_phone_, _last_name_, _middle_name_, patient_photo, patient_photo_date, preferred_language, primary_care_physician, primary_insurance, _race_, _responsible_party_name_, _responsible_party_relation_, _responsible_party_phone_, _responsible_party_email_, secondary_insurance, _social_security_number_, _state_, tertiary_insurance, _zip_code_, id, offices, default_pharmacy, updated_at 
* Includes a button for user (patient) to start over
* When the form is submitted, the form is validated
    * If the form is valid, the patient's record is updated with the form data. 
        * If no errors occur with the patient record update, the appointment is marked as checked-in (status=Arrived) 
    * If the form is not valid, the user is returned to the form page with errors indicated