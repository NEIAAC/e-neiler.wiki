# Fields

Instructions on how to fill inputs and what each one does.

### Host
* Check your email provider for documentation on the correct SMTP host.
* Gmail uses `smtp.gmail.com`.

### Port
* Check your email provider for documentation on the correct SMTP port.
* Common ports are 587 (TLS) and 465 (SSL).
* Gmail uses port `587`.

### Username
* Check your email provider for documentation on what to use as the SMTP username.
* Gmails uses the full email address, e.g `example@gmail.com`.

### Password
* Check your email provider for documentation on what to use as the SMTP password.
* Gmail needs you to generate an app password from the account page to use in external applications, using your normal account password will not work!

### Subject
* Used as the email title.
* Use `${VARIABLE_ID}` for dynamic content. e.g `Weekly Report - ${DATE}`.

### CC
* This field is **optional**.
* Separate multiple emails with commas, e.g `person1@example.com,person2@example.com`.
* Use `${VARIABLE_ID}` for dynamic content. e.g `${CC_1},not-dynamic@example.com,${CC_2}`.

### BCC
* This field is **optional**.
* Separate multiple emails with commas, e.g `person1@example.com, person2@example.com`.
* Use `${VARIABLE_ID}` for dynamic content. e.g `${BCC_1},not-dynamic@example.com,${BCC_2}`.

### Body
* Pick a text or HTML file for your email body.
* Use `${VARIABLE_ID}` for dynamic content. e.g `Hello ${NAME}, your new balance is ${AMOUNT}`.

### Table
* Pick a table file to get dynamic content from.
* The file picker that opens will only allow supported file types.
* Each row represents an email to be sent, the **first row** is used to get the column names and is therefore **skipped/reserved**.
***
* The **1st column** is *always* the address to send the email to and is **required**, you can still change it's name to whatever you want.
***
* The **2nd column** will *always* represent the array of files to attach to the email and **can be left empty**, you can also name it anything.
* You can attach multiple files by separating them with commas, e.g `file1.pdf,file2.pdf`.
* Read the next item on this guide for more details on how files are loaded from paths using their name.
***
* Every other column should be named and used for dynamic content.
* When writing dynamic content, the table file must have columns with the name of every variable used in any other field.
* You can leave columns empty in rows where you don't need that dynamic content.

### Attachments
* Pick a directory to get attachments from.
* The app expects every attachment that is going to be used to be in that single directory
* Each file in the second column of the table is then loaded by joining the picked directory with the file name from the table.

# Tips

Actions to take in consideration before sending emails.

* Test with a controlled small group first.
* Double-check all input fields.
* Ensure all attachments files exist in the attachment directory beforehand.
* Watch for error messages in the run logs, they will be shown in red.
* If you can't understand a certain section of the documentation, the examples in [this](https://github.com/NEIAAC/e-neiler/tree/main/example) folder may help you.

# Troubleshooting

Commons issues and their respective solutions.

#### Authentication failed
* Check the username/password used and read the guide section relating to these fields again.

#### Connection refused
* Verify SMTP host and port.