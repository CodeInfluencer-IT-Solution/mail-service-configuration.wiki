# Mail Services Configuration
## G Suite
Syncing via oAuth is not possible.

* Protocol: IMAP
* Server: imap.gmail.com
* Port: 993
* Username: [your-email@gmail.com](mailto:your-email@gmail.com)
* Password: [App-Specific Password](https://support.google.com/accounts/answer/185833)
* Encryption: SSL

1. As G Suite admin in "Apps -> G Suite -> Settings for Gmail -> End User Access" make sure that POP and IMAP access is enabled.
2. Enable 2-Step Verification, create an App Password and use it. According to G Suite support App Passwords will work forever - this authentication method will not be deprecated in the future.
3. Log in as a user in Gmail and enable IMAP in Settings --> Forwarding and POP/IMAP.
4. Confirm that the "Encryption" dropdown at Mailbox Settings --> Connection Settings --> Fetching Emails is set to "SSL" as opposed to "TLS".

New GSuite accounts may receive the following error: imap_open(): Couldn't open stream {imap.gmail.com:993/imap/ssl}. Retrying PLAIN authentication after [ALERT] Please log in via your web browser: support.google.com/mail/acco. Just wait for a day and it will disappear.

## Gmail
Syncing via oAuth is not possible.

* Protocol: IMAP
* Server: imap.gmail.com
* Port: 993
* Username: [your-email@gmail.com](mailto:your-email@gmail.com)
* Password: [App-Specific Password](https://support.google.com/accounts/answer/185833)
* Encryption: SSL

Enable 2-Step Verification, create an App Password and use it. According to Google support App Passwords will work forever - this authentication method will not be deprecated in the future.
In Gmail enable IMAP in "Settings -> Forwarding and POP/IMAP -> IMAP access".
Possible Issues

# Microsoft 365 Office Exchange
* Protocol: IMAP
* Server: outlook.office365.com
* Port: 993
* Encryption: SSL