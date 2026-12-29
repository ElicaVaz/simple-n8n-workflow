# simple-n8n-workflow

Objective: when a person has an issue and adds it on the google sheet it will send an email message thanking for the contact, add the email as a contact and send an email message notifying me that there is a new person having an issue.

How it works:

1.Trigger: the flow starts when a new line is added on "Sheet1" on Google Sheets.
2.Gmail Node: it sends an email message to the email account listed thanking the person for the contact
3.Contact Node: it adds the email as a contact 
4.Gmail Node: it sends a message to my email notifying me that there is a new contact and describing the name, email and description of the issue the person is having
