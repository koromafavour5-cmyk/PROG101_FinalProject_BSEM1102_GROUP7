1. SYSTEM INITIALISATION

CONSTANT EMERGENCY_PRIORITY ← 3
CONSTANT URGENT_PRIORITY    ← 2
CONSTANT ROUTINE_PRIORITY   ← 1

CONSTANT ROUTINE_WAIT_LIMIT ← 60 MINUTES
CONSTANT ABSENCE_LIMIT      ← 15 MINUTES

DECLARE Patient_List AS LIST OF PATIENT_RECORD
DECLARE Appointment_List AS LIST OF APPOINTMENT_RECORD

DECLARE Next_Queue_Number AS INTEGER ← 1
DECLARE System_Active AS BOOLEAN ← TRUE

Patient record structure

RECORD PATIENT_RECORD
    Patient_ID          : INTEGER
    Patient_Name        : STRING
    Patient_Age         : INTEGER
    Danger_Sign         : BOOLEAN
    Pregnancy_Status    : BOOLEAN
    Pain_Level          : STRING
    Triage_Category     : STRING
    Priority_Level      : INTEGER
    Arrival_Time        : DATETIME
    Call_Time           : DATETIME
    Step_Out_Time       : DATETIME
    Patient_Status      : STRING
    Waiting_Time        : INTEGER
END RECORD

2. MAIN CONTROL ALGORITHM

Algorithm 1: Clinic Queue Management

BEGIN ALGORITHM Clinic_Queue_System

    INITIALISE System_Active ← TRUE

    WHILE System_Active = TRUE DO

        DISPLAY "CLINIC QUEUE SL"
        DISPLAY "----------------------------"
        DISPLAY "1. Register Patient"
        DISPLAY "2. Call Next Patient"
        DISPLAY "3. Record Patient Absence"
        DISPLAY "4. Process Patient Return"
        DISPLAY "5. Book Follow-up Appointment"
        DISPLAY "6. Generate Daily Report"
        DISPLAY "7. Save Daily Records"
        DISPLAY "8. Exit System"

        INPUT User_Choice

        CASE User_Choice OF

            1:
                CALL Register_Patient

            2:
                CALL Call_Next_Patient

            3:
                CALL Record_Absence

            4:
                CALL Process_Return

            5:
                CALL Book_Appointment

            6:
                CALL Generate_Daily_Report

            7:
                CALL Save_Daily_Records

            8:
                System_Active ← FALSE

            OTHERWISE:
                DISPLAY "ERROR: Invalid menu selection."

        END CASE

    END WHILE

    DISPLAY "CLINIC QUEUE SL SYSTEM TERMINATED."

END ALGORITHM

3. PATIENT REGISTRATION MODULE

Algorithm 2: Register Patient

PROCEDURE Register_Patient

    DECLARE New_Patient AS PATIENT_RECORD

    DISPLAY "ENTER PATIENT INFORMATION"

    INPUT New_Patient.Patient_Name

    IF TRIM(New_Patient.Patient_Name) = "" THEN
        DISPLAY "ERROR: Patient name cannot be empty."
        RETURN
    END IF

    INPUT New_Patient.Patient_Age

    IF New_Patient.Patient_Age < 0 OR
       New_Patient.Patient_Age > 120 THEN

        DISPLAY "ERROR: Invalid age entered."
        RETURN

    END IF

    INPUT New_Patient.Danger_Sign
    INPUT New_Patient.Pregnancy_Status
    INPUT New_Patient.Pain_Level

    New_Patient.Patient_ID ← Next_Queue_Number

    New_Patient.Arrival_Time ← CURRENT_DATETIME

    CALL Determine_Triage(New_Patient)

    New_Patient.Patient_Status ← "WAITING"

    APPEND New_Patient TO Patient_List

    DISPLAY "REGISTRATION SUCCESSFUL"
    DISPLAY "QUEUE NUMBER: ", Next_Queue_Number
    DISPLAY "TRIAGE CATEGORY: ", New_Patient.Triage_Category

    Next_Queue_Number ← Next_Queue_Number + 1

END PROCEDURE

4. TRIAGE CLASSIFICATION MODULE

Algorithm 3: Determine Patient Priority

PROCEDURE Determine_Triage(REFERENCE Patient)

    IF Patient.Danger_Sign = TRUE THEN

        Patient.Triage_Category ← "EMERGENCY"
        Patient.Priority_Level ← EMERGENCY_PRIORITY

    ELSE IF Patient.Patient_Age < 5 OR
            Patient.Pregnancy_Status = TRUE OR
            Patient.Pain_Level = "SEVERE" THEN

        Patient.Triage_Category ← "URGENT"
        Patient.Priority_Level ← URGENT_PRIORITY

    ELSE

        Patient.Triage_Category ← "ROUTINE"
        Patient.Priority_Level ← ROUTINE_PRIORITY

    END IF

END PROCEDURE

5. QUEUE PRIORITY MANAGEMENT MODULE

Algorithm 4: Update Waiting Patient Priorities

PROCEDURE Update_Queue_Priorities

    FOR EACH Patient IN Patient_List DO

        IF Patient.Patient_Status = "WAITING" THEN

            Patient.Waiting_Time ←
                MINUTES_BETWEEN(
                    Patient.Arrival_Time,
                    CURRENT_DATETIME
                )

            IF Patient.Triage_Category = "ROUTINE" AND
               Patient.Waiting_Time > ROUTINE_WAIT_LIMIT THEN

                Patient.Triage_Category ← "URGENT"
                Patient.Priority_Level ← URGENT_PRIORITY

            END IF

        END IF

    END FOR

END PROCEDURE

6. NEXT PATIENT SELECTION MODULE

Algorithm 5: Call Next Patient

PROCEDURE Call_Next_Patient

    DECLARE Selected_Patient AS PATIENT_RECORD
    DECLARE Patient_Found AS BOOLEAN ← FALSE

    CALL Update_Queue_Priorities

    FOR EACH Patient IN Patient_List DO

        IF Patient.Patient_Status = "WAITING" OR
           Patient.Patient_Status = "RETURNED" THEN

            IF Patient_Found = FALSE THEN

                Selected_Patient ← Patient
                Patient_Found ← TRUE

            ELSE IF Patient.Priority_Level >
                    Selected_Patient.Priority_Level THEN

                Selected_Patient ← Patient

            ELSE IF Patient.Priority_Level =
                    Selected_Patient.Priority_Level AND
                    Patient.Arrival_Time <
                    Selected_Patient.Arrival_Time THEN

                Selected_Patient ← Patient

            END IF

        END IF

    END FOR

    IF Patient_Found = FALSE THEN

        DISPLAY "NO PATIENTS AVAILABLE IN THE QUEUE."
        RETURN

    END IF

    Selected_Patient.Patient_Status ← "CALLED"
    Selected_Patient.Call_Time ← CURRENT_DATETIME

    Selected_Patient.Waiting_Time ←
        MINUTES_BETWEEN(
            Selected_Patient.Arrival_Time,
            Selected_Patient.Call_Time
        )

    DISPLAY "NEXT PATIENT"
    DISPLAY "QUEUE NUMBER: ", Selected_Patient.Patient_ID
    DISPLAY "PATIENT NAME: ", Selected_Patient.Patient_Name
    DISPLAY "TRIAGE LEVEL: ", Selected_Patient.Triage_Category

END PROCEDURE

7. TEMPORARY ABSENCE MANAGEMENT

Algorithm 6: Record Patient Absence

PROCEDURE Record_Absence

    INPUT Requested_Queue_Number

    Patient ← FIND_PATIENT(Requested_Queue_Number)

    IF Patient DOES NOT EXIST THEN

        DISPLAY "ERROR: Patient record not found."
        RETURN

    END IF

    IF Patient.Patient_Status <> "WAITING" AND
       Patient.Patient_Status <> "RETURNED" THEN

        DISPLAY "Patient is not eligible for temporary absence."
        RETURN

    END IF

    Patient.Step_Out_Time ← CURRENT_DATETIME
    Patient.Patient_Status ← "TEMPORARILY_ABSENT"

    DISPLAY "PATIENT ABSENCE RECORDED."

END PROCEDURE

Algorithm 7: Process Patient Return

PROCEDURE Process_Return

    INPUT Requested_Queue_Number

    Patient ← FIND_PATIENT(Requested_Queue_Number)

    IF Patient DOES NOT EXIST THEN

        DISPLAY "ERROR: Patient record not found."
        RETURN

    END IF

    IF Patient.Patient_Status <> "TEMPORARILY_ABSENT" THEN

        DISPLAY "ERROR: No active absence record."
        RETURN

    END IF

    Absence_Duration ←
        MINUTES_BETWEEN(
            Patient.Step_Out_Time,
            CURRENT_DATETIME
        )

    IF Absence_Duration <= ABSENCE_LIMIT THEN

        Patient.Patient_Status ← "RETURNED"

        DISPLAY "PATIENT RETURNED SUCCESSFULLY."
        DISPLAY "ORIGINAL QUEUE POSITION RETAINED."

    ELSE

        Patient.Patient_Status ← "MISSED"

        DISPLAY "RETURN PERIOD EXCEEDED."
        DISPLAY "PATIENT STATUS UPDATED TO MISSED."

    END IF

END PROCEDURE

8. FOLLOW-UP APPOINTMENT MODULE

Algorithm 8: Book Appointment

PROCEDURE Book_Appointment

    INPUT Patient_ID
    INPUT Appointment_Date

    IF FIND_PATIENT(Patient_ID) = NOT FOUND THEN

        DISPLAY "ERROR: Invalid patient identification."
        RETURN

    END IF

    IF Appointment_Date < CURRENT_DATE THEN

        DISPLAY "ERROR: Past dates are not permitted."
        RETURN

    END IF

    IF APPOINTMENT_EXISTS(Appointment_Date) = TRUE THEN

        DISPLAY "ERROR: Selected appointment date is unavailable."
        RETURN

    END IF

    CREATE Appointment_Record

    STORE Patient_ID
    STORE Appointment_Date

    APPEND Appointment_Record TO Appointment_List

    DISPLAY "APPOINTMENT BOOKED SUCCESSFULLY."

END PROCEDURE

9. DAILY REPORTING MODULE

Algorithm 9: Generate Daily Report

PROCEDURE Generate_Daily_Report

    DECLARE Patients_Seen AS INTEGER ← 0
    DECLARE Total_Waiting_Time AS INTEGER ← 0

    DECLARE Emergency_Count AS INTEGER ← 0
    DECLARE Urgent_Count AS INTEGER ← 0
    DECLARE Routine_Count AS INTEGER ← 0

    FOR EACH Patient IN Patient_List DO

        IF Patient.Patient_Status = "CALLED" THEN

            Patients_Seen ← Patients_Seen + 1

            Total_Waiting_Time ←
                Total_Waiting_Time + Patient.Waiting_Time

            CASE Patient.Triage_Category OF

                "EMERGENCY":
                    Emergency_Count ← Emergency_Count + 1

                "URGENT":
                    Urgent_Count ← Urgent_Count + 1

                "ROUTINE":
                    Routine_Count ← Routine_Count + 1

            END CASE

        END IF

    END FOR

    IF Patients_Seen > 0 THEN

        Average_Waiting_Time ←
            Total_Waiting_Time / Patients_Seen

    ELSE

        Average_Waiting_Time ← 0

    END IF

    DISPLAY "CLINIC QUEUE SL - DAILY REPORT"
    DISPLAY "--------------------------------"

    DISPLAY "TOTAL PATIENTS SEEN: ", Patients_Seen

    DISPLAY "AVERAGE WAITING TIME: ",
            Average_Waiting_Time, " MINUTES"

    DISPLAY "EMERGENCY CASES: ", Emergency_Count
    DISPLAY "URGENT CASES: ", Urgent_Count
    DISPLAY "ROUTINE CASES: ", Routine_Count

END PROCEDURE

10. DATA STORAGE AND SYNCHRONISATION MODULE

Algorithm 10: Save Daily Records

PROCEDURE Save_Daily_Records

    WRITE Patient_List TO LOCAL_STORAGE
    WRITE Appointment_List TO LOCAL_STORAGE

    IF STORAGE_SUCCESSFUL = FALSE THEN

        DISPLAY "ERROR: Unable to save records."
        RETURN

    END IF

    DISPLAY "RECORDS SAVED LOCALLY."

    IF INTERNET_CONNECTION = AVAILABLE THEN

        SYNCHRONISE LOCAL_STORAGE WITH REMOTE_DATABASE

        DISPLAY "RECORD SYNCHRONISATION COMPLETED."

    ELSE

        DISPLAY "OFFLINE MODE: RECORDS STORED LOCALLY."
        DISPLAY "SYNCHRONISATION WILL BE ATTEMPTED LATER."

    END IF

END PROCEDURE

END OF SYSTEM ALGORITHMS
