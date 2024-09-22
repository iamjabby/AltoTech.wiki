# System Architecture 

<img width="824" alt="Screenshot 2567-09-23 at 02 21 40" src="https://github.com/user-attachments/assets/6a73a1e8-2e1b-4c0c-a183-289513889964">

The system starts with the IAQ Agents reading data from the CSV file every 5 seconds, which is then sent to CrateDB. CrateDB stores all the IAQ data from various rooms in real-time. The Alert Agent monitors the data stored in the database, and when it detects that the values exceed the specified thresholds, the system sends notifications to the responsible technicians.
