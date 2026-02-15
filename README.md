🔹 Title

Log Monitoring & Analysis of Authentication Events

🔹 Objective

To analyze system authentication logs to detect suspicious activities such as failed login attempts, brute-force attacks, and unauthorized access.

🔹 Tools Used

Ubuntu Linux (Local VM)

Authentication log file (/var/log/auth.log)

Linux command-line utilities (grep, less)

🔹 Procedure

Accessed the authentication log file.

Searched for failed login attempts using grep.

Reviewed successful login entries.

Identified suspicious patterns such as repeated failures.

Analyzed timestamps and source IP addresses.

Command used:

sudo grep "Failed password" /var/log/auth.log

🔹 Observations

Multiple failed SSH login attempts detected from the same IP address.

Login attempts used common usernames such as root and admin.

A successful login occurred after several failures.

Some login activity occurred at unusual hours.

🔹 Analysis

The repeated failed login attempts indicate a possible brute-force attack.
The successful login after multiple failures suggests potential credential compromise.
Unusual login timing further strengthens suspicion of unauthorized access.

🔹 Result

Suspicious authentication activity was detected, indicating potential brute-force attempts and unauthorized system access.

🔹 Conclusion

Log monitoring is an effective method to detect security incidents.
Proper controls such as strong passwords, account lockouts, and intrusion detection systems should be implemented to enhance system security.
