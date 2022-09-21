To be able to use the Compute Canada Pipeline, several steps are required. You have to create a Globus account that should be linked to both your McGill and Compute Canada accounts. Hence, you will be able to send files to the Compute Canada supercomputer, like videos to be analyzed by DeepLabCut, or retrieve analyzed video

# I.  Create a Compute Canada Account
1. In order to use Compute Canada, you have to create an account at the following URL:
[https://ccdb.computecanada.ca/account_application](https://ccdb.computecanada.ca/account_application). 
2. Fill in your information. 
PS: you need your sponsor CCRI. 
**Important**: You have to wait for your account to be approved and Cecilia to approve the sponsorship before going to the next step


# II.  Link your Globus and Organization accounts
1. Go to: [https://app.globus.org](https://app.globus.org)
2. Select your organization
   _ex: McGill University_

3. It will open a page where you have to connect to your organization's email account and accept the Globus privacy policy

# III.  Link your Globus and Compute Canada accounts
1. Once connect to Globus, go to the menu **'Account'** then in the submenu **'Link Another Identity'**
and select “Compute Canada”. 

<img src="https://user-images.githubusercontent.com/103222387/191579173-c3a1078f-1b06-4bcb-a597-a50e9c0a8b34.png" alt="drawing" width="650"/>. 

2. It should open a page that will allow you to link your Compute Canada and Globus account. 
You can check that it works by checking the following:   
Under the “**Manage Identities**” menu, you should have both your institution and Compute Canada accounts.

<img src="https://user-images.githubusercontent.com/103222387/191558594-90c399b9-2e1b-4aec-a7f5-3c680f4a3674.png" alt="drawing" width="650"/>. 

Last but not least, you should add your Compute Canada Cluster to your collections:
1. Go under **Collections**>**Search All Collections** (Top-right corner), and look for your cluster. 

   _ex: "Compute Canada - Narval"_
2.  Select the collection, and click "**Open in File Manager**". 
3.  Press continue. 

<img src="https://user-images.githubusercontent.com/103222387/191569617-b3961bd9-5533-46bb-871d-33725d346b9f.png" alt="drawing" width="450"/>. 

4. Select your Compute Canada on the pop-up page to allow the connection to the selected collection. 

# IV.  Install Globus Connect Personnal (GCP)
1. Install GCP here: [https://www.globus.org/globus-connect-personal](https://www.globus.org/globus-connect-personal) for your laptop OS (macOS, Windows, Linux)
# V.  Allow GCP to access specific folder/hard drive
To transfer files to Compute Canada directly from an external hard drive/USB-Key, you have to give Globus access to this specific volume. Here are the different steps
1. Open **Globus Connect Personal** > **Preferences…**

2. Go under the Access menu, and click the + button on the bottom-left corner

3. Look for your external hard drive and just click ‘Open’, it should be added to the list of 'Accessible Directories and Files'.

