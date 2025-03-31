⚙️ Script Execution Flow
1.	Log Cleanup:
	
         * Deletes old log files (failed_ips.txt, debug_log.txt, etc.)
	 - Ensures a clean environment before processing logs.
		
2.	Log Extraction:
	* Scans the SMTP-Activity.log for repeated failed login attempts.
	* Extracts offending IPs into failed_ips.txt.

3.	Blocking IPs:
	* Adds the extracted IPs to MailEnable's SMTP access control list (SMTP-DENY.TAB).

4.	Whitelist Handling:
	* Removes whitelisted IPs (from VIP_IPS.txt) from the block list to prevent accidental blacklisting.

5.	Debug Logging:
	Records script execution details for review and troubleshooting.

