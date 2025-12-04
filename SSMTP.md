Saving this for future use: 
A) Email

1) Installing ssmtp:
sudo apt-get update
sudo apt-get install ssmtp

2) Editing ssmtp conf:
sudo nano /etc/ssmtp/ssmtp.conf

Here is the configuration (don't forget to use your own email):
root=fpaligu@champlain.edu
mailhub=smtp.gmail.com:587
AuthUser=fpaligu@champlain.edu
AuthPass="Your Auth Pass - no spaces"
UseSTARTTLS=Yes

Note: I used quotation marks for AuthPass field to indicate the example. You should not use that with actual string. 

3) Sending email (don't forget to use your own email):
echo "To: fpaligu@champlain.edu" > emailform.txt
echo "Subject: Security Incident" >> emailform.txt
echo "Test" >> emailform.txt
cat emailform.txt | ssmtp [fpaligu@champlain.edu](mailto:fpaligu@champlain.edu)