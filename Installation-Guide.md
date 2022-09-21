To be able to use the Compute Canada Pipeline, several steps are required. You have to create a Globus account that should be linked to both your McGill and Compute Canada account. Hence, you will be able to send files to the Compute Canada supercomputer, like video to be analyzed by DeepLabCut, or retrieve analyzed video

# I.  Create a Compute Canada Account
In order to use Compute Canada, you have to create an account at the following URL:
[https://ccdb.computecanada.ca/account_application](https://ccdb.computecanada.ca/account_application)

Fill your information, for the Institution select the following:

and as for the sponsor, use this : yda-792-01. It is the identification number of Cecilia Flores
Important: You have to wait for your account to be approved and Cecilia to approve the sponsorship before going to the next step


# II.  Link your Globus account to your McGill email address
Go to: [https://app.globus.org](https://app.globus.org)
Select McGill University as your organization

It will open a page where you have to connect to your McGill Outlook email account and accept the Globus privacy policy

# III.  Link your Globus and Compute Canada Account:
Once connect to Globus, go to the menu 1 Account then in the submenu 2 Manage Identities:


and select “Compute Canada”. 
It should open a page that will allow you to link your Compute Canada and Globus account
You can check that it works by checking the following: 
Under the “Manage Identities” menu, you should have both your McGill and Compute Canada accounts:

Last but not least, you should add your 

# IV.  Install Globus Connect Personnal (GCP)
Install GCP here: [https://www.globus.org/globus-connect-personal](https://www.globus.org/globus-connect-personal) for your laptop OS (macOS, Windows, Linux)


Allow GCP to access specific folder/hard drive
To transfer files to Compute Canada directly from an external hard drive/USB-Key, you have to give Globus access to this specific volume. Here are the different steps
Open Globus Connect Personal > Preferences…


Go under the Access menu, and click the + button on the bottom-left corner

Look for your external hard drive and just click ‘Open’, it should be added to the list of ‘Accessible Directories and Files'.
