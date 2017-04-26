
## Background

DrChrono is a mobile-friendly Electronic Health Record system with a powerful API. This project, DrChrono Kiosk, is written for a DrChrono hackathon with [general requirements](https://github.com/JDougherty/api-example-django/blob/82b352dad2285eda35613944473e4d80128b81e4/docs/requirements.md) and a [skeleton project](https://github.com/JDougherty/api-example-django/tree/2569280d001205b2760d4be1d4c5eacfe1c94e97) provided by DrChrono. 

DrChrono Kiosk is web application intended to be deployed to a computer kiosk. The application allows patients to check themselves in to appointments and verify and update their demographic information electronically, as opposed to checkin in with a receptionist and writing information on paper forms. 

## Requirements 

1. Kiosk must integrate with DrChrono EHR Schedule
1. Must provide a Landing page
    1. Landing page must provide a way to authorize via DrChrono OAuth API
        1. After authorizing, user (physician/office) must be directed to dashboard
    1. Landing page must provide informative details about Kiosk
    1. Landing page must redirect to Check In page if user is already authorized
1. Must provide a doctor dashboard
    1. Dashboard must display all of today's appointments
        1. Each appointment must show: patient's name, appointment status, scheduled start time, scheduled end time, scheduled duration
            1. If status == "Arrived"
                1. must show **WAIT_TIME** 
                1. must include "Begin Session" button to update appointment status
            1. If status == "In Session"
                1. must show **SESSION_RUNTIME** 
                1. must show "End Session" button to update appointment status
            1. if status == "Complete"
                1. must show "**SESSION_RUNTIME** and **WAIT_TIME**
    1. Dashboard must provide a way to "enter kiosk mode", i.e, load the Check In page
    1. Dashboard should have a method to automatically/manually refresh the appointment data
1. Must provide a self Check In page
    1. Must provide a form to locate an appointment, searching by first/last name, both requireds
        1. Search form must look for appointments with first/last name in all today's appointments
        1. If appointment is found, 
            1. must show the patient name, appointment status, scheduled start time, scheduled end time, scheduled duration, and a "Go Back" button to return to the start page
            1. If status is 'Confirmed'
                1. must show a button to Check-In, brings patient to Verify Records page 
            1. Else, if status is 'Arrived'
                1. notify user that they have already checked-in
            1. Else, if status i 'Completed'
                1. must show a button to start a Check0out Survey, brings patient to Check Out Survey page
            1. Else 
                1. notify user that their appointment is not eligible for check-in
            1. Should automatically redirect to Check In page after 30 seconds of inactivity
        1. If appointment is not found, notify user that no appointment was found
        1. Any notifications should disappear after 30 seconds
1. Must provide a Verify Records page
    1. Must provide a form for the patient's record
    1. Valid submitted form must:
        1. update patient record
        1. set appointment status to 'Arrived'
    1. Must include a "start over" button, bringing the user back to the Check In page
    1. Should automatically redirect to Check In page after 60 seconds of inactivity

            
            