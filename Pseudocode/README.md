BEGIN

    INITIALIZE Patient_List
    INITIALIZE Queue_Number = 1

    REPEAT

        DISPLAY "WELCOME TO CLINIC QUEUE SL"
        DISPLAY "1. Register Patient"
        DISPLAY "2. Call Next Patient"
        DISPLAY "3. Handle Patient Return"
        DISPLAY "4. Book Follow-up Appointment"
        DISPLAY "5. Generate Daily Report"
        DISPLAY "6. Save Records"
        DISPLAY "7. Exit"

        INPUT Choice

        IF Choice = 1 THEN
            CALL Register_Patient

        ELSE IF Choice = 2 THEN
            CALL Call_Next_Patient

        ELSE IF Choice = 3 THEN
            CALL Handle_Return

        ELSE IF Choice = 4 THEN
            CALL Book_Appointment

        ELSE IF Choice = 5 THEN
            CALL Daily_Report

        ELSE IF Choice = 6 THEN
            CALL Save_Day

        ELSE IF Choice = 7 THEN
            DISPLAY "Thank you for using Clinic Queue SL"

        ELSE
            DISPLAY "Invalid option"

        END IF
BEGIN Register_Patient

    INPUT Patient_Name
    INPUT Patient_Age

    IF Patient_Name = EMPTY THEN
        DISPLAY "Name is required"
        RETURN
    END IF

    IF Patient_Age < 0 OR Patient_Age > 120 THEN
        DISPLAY "Invalid age"
        RETURN
    END IF

    INPUT Danger_Sign
    INPUT Pregnancy_Status
    INPUT Pain_Level

    CALL Triage_Level

    ASSIGN Queue_Number
    RECORD Arrival_Time
    SET Patient_Status = "WAITING"

    ADD Patient TO Patient_List

    INCREMENT Queue_Number

    DISPLAY "Patient registered successfully"
    DISPLAY "Your queue number is ", Queue_Number - 1

END
    UNTIL Choice = 7

END
BEGIN Triage_Level

    IF Danger_Sign = TRUE THEN

        Triage = "EMERGENCY"
        Priority = 3

    ELSE IF Patient_Age < 5 OR
            Pregnancy_Status = TRUE OR
            Pain_Level = "SEVERE" THEN

        Triage = "URGENT"
        Priority = 2

    ELSE

        Triage = "ROUTINE"
        Priority = 1

    END IF

END
BEGIN Call_Next_Patient

    CHECK waiting patients

    IF No patient is WAITING THEN

        DISPLAY "Queue is empty"

    ELSE

        UPDATE routine patients who have waited
        MORE THAN 60 minutes to URGENT

        SELECT patient with highest Priority

        IF two or more patients have equal Priority THEN

            SELECT patient with earliest Arrival_Time

        END IF

        SET Patient_Status = "CALLED"

        RECORD Call_Time

        DISPLAY Patient_Queue_Number

    END IF

END
BEGIN Handle_Return

    INPUT Patient_Queue_Number

    RECORD Return_Time

    CALCULATE Absence_Time

    IF Absence_Time <= 15 minutes THEN

        SET Patient_Status = "RETURNED"

        DISPLAY "Patient retains their place"

    ELSE

        SET Patient_Status = "MISSED"

        DISPLAY "Patient marked as MISSED"

    END IF

END
BEGIN Book_Appointment

    INPUT Patient_Queue_Number
    INPUT Appointment_Date

    IF Appointment_Date < Current_Date THEN

        DISPLAY "Invalid date"

    ELSE IF Appointment_Date is already taken THEN

        DISPLAY "Date already booked"

    ELSE

        SAVE Appointment_Date

        DISPLAY "Appointment booked successfully"

    END IF

END
BEGIN Daily_Report

    COUNT Patients_Seen

    CALCULATE Total_Waiting_Time

    CALCULATE Average_Waiting_Time =
        Total_Waiting_Time / Patients_Seen

    COUNT Emergency_Patients
    COUNT Urgent_Patients
    COUNT Routine_Patients

    DISPLAY Patients_Seen
    DISPLAY Average_Waiting_Time
    DISPLAY Emergency_Patients
    DISPLAY Urgent_Patients
    DISPLAY Routine_Patients

END
BEGIN Save_Day

    SAVE Patient_List
    SAVE Queue_Numbers
    SAVE Arrival_Times
    SAVE Call_Times
    SAVE Patient_Status

    DISPLAY "Records saved successfully"

    IF Internet_Connection = AVAILABLE THEN

        SYNCHRONIZE Records

    ELSE

        DISPLAY "Records saved offline"

    END IF

END
