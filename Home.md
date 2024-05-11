# Migrating a Mac from one Jamf server to another

  

To consolidate on one Jamf instance, or migrate from on-prem Jamf to
cloud Jamf, you either have to re-enroll your Macs manually, or find a
way to migrate them.

Macs can be migrated from one Jamf to another by setting up one of these
two scripts to handle the migration and using a policy in the source
Jamf to run the script.

-   jamf-migrate-to-user-enrolled
-   jamf-migrate-to-prestage-enrolled  
      

Both scripts will remove the existing MDM profile, then enroll the Mac
in the destination Jamf.  As the names indicate, the end result is a
user-enrolled Mac or a prestage-enrolled Mac.    
It doesn't matter if the Mac was originally prestage-enrolled or
user-enrolled - both scripts can use the Jamf API to remove the MDM
Profile on prestage-enrolled Macs when the profile is marked
non-removable.

Both will require the end-user to enter their password in order to
install the new MDM Profile.  There's no way around that, Apple doesn't
allow automating that part.  
However the scripts will temporarily elevate the console user to Admin
(if they are not already) - then demote them back to Standard when
finished.

Since user interaction is required, the scripts will prompt the user
with instructions - and, re-prompt in some cases (e.g to click "Install"
on the profile).  There are "DIALOG\_" variables at the top that can be
used to customize the messages for your organization.

  

**jamf-migrate-to-user-enrolled  
  
**To use this script you will need an Enrollment Invitation in the
destination Jamf, configured to not require login.  
The script will use this to download the enrollment profile, to install
the new MDM Profile.

-   Add the script to the source Jamf
-   Add a policy to run the script
    -   Parameter 4: Invitation ID for the no-login Enrollment
        Invitation (last part of the invite URL, or listed in Enrollment
        Invitations)
    -   Parameter 5: Destination Jamf server - e.g newjamf.jamfcloud.com
    -   Parameter 6: Source Jamf server, for using the API to remove MDM
    -   Parameter 7: Source Jamf api auth - "user:password" (without
        quotes) which has been base64-encoded
        -   The API account must have permissions to permissions to
            Create/Read/Update Computers, Flush MDM Commands, and send
            the Computer Unmanage command
-   Scope the policy to Macs you wish to migrate.  It's probably best to
    run it from Self Service rather than at check-in.

  
Edit the following variables in the script to customize the dialog
messages.

-   DIALOG_TITLE="ORGANIZATION NAME"
-   DIALOG_JAMF_DEST="the new Jamf server"
-   DIALOG_ORG_NAME="Company"

  

When the script runs, the user is prompted with:

<img src="attachments/540311553/540311555.png" draggable="false"
data-image-src="attachments/540311553/540311555.png"
data-unresolved-comment-count="0" data-linked-resource-id="540311555"
data-linked-resource-version="1" data-linked-resource-type="attachment"
data-linked-resource-default-alias="image-2024-5-9_20-55-2.png"
data-base-url="https://wikis.utexas.edu"
data-linked-resource-content-type="image/png"
data-linked-resource-container-id="540311553"
data-linked-resource-container-version="4" width="360" />

  

That dialog will disappear after 5 seconds however.  Then the user is
prompted with:  
  
 MacOS \< 13                                                           
                          MacOS \>= 13

<img src="attachments/540311553/540311556.png" draggable="false"
data-image-src="attachments/540311553/540311556.png"
data-unresolved-comment-count="0" data-linked-resource-id="540311556"
data-linked-resource-version="1" data-linked-resource-type="attachment"
data-linked-resource-default-alias="image-2024-5-9_20-55-40.png"
data-base-url="https://wikis.utexas.edu"
data-linked-resource-content-type="image/png"
data-linked-resource-container-id="540311553"
data-linked-resource-container-version="4" height="250" />        
<img src="attachments/540311553/540311557.png" draggable="false"
data-image-src="attachments/540311553/540311557.png"
data-unresolved-comment-count="0" data-linked-resource-id="540311557"
data-linked-resource-version="1" data-linked-resource-type="attachment"
data-linked-resource-default-alias="image-2024-5-9_20-56-14.png"
data-base-url="https://wikis.utexas.edu"
data-linked-resource-content-type="image/png"
data-linked-resource-container-id="540311553"
data-linked-resource-container-version="4" height="250" />

  

At this point the MDM Profile has not been removed and the user is not
elevated to Admin.  However some basic inventory info from the source
Jamf has been saved to a plist (including EA values, which you can
customize) for use later (not done by the migration script).  
And the enrollment profile has been downloaded using the invitation
ID.  
  
Once they click OK, the MDM Profile is removed, and once it's gone, the
new one is installed from the enrollment profile and the user is
elevated to Admin to approve it.

The script will prompt the user to install the profile periodically
(time values at the top of the script) until it detects that the new
profile is installed & approved.

<img src="attachments/540311553/540311559.png" draggable="false"
data-image-src="attachments/540311553/540311559.png"
data-unresolved-comment-count="0" data-linked-resource-id="540311559"
data-linked-resource-version="1" data-linked-resource-type="attachment"
data-linked-resource-default-alias="image-2024-5-9_21-7-15.png"
data-base-url="https://wikis.utexas.edu"
data-linked-resource-content-type="image/png"
data-linked-resource-container-id="540311553"
data-linked-resource-container-version="4" width="400" />

  
Once the profile is installed, the user is demoted (if they were not
originally Admin) and they get a message that the migration is complete:

<img src="attachments/540311553/540311560.png" draggable="false"
data-image-src="attachments/540311553/540311560.png"
data-unresolved-comment-count="0" data-linked-resource-id="540311560"
data-linked-resource-version="1" data-linked-resource-type="attachment"
data-linked-resource-default-alias="image-2024-5-9_21-8-11.png"
data-base-url="https://wikis.utexas.edu"
data-linked-resource-content-type="image/png"
data-linked-resource-container-id="540311553"
data-linked-resource-container-version="4" width="380" />

  

**jamf-migrate-to-prestage-enrolled**

  
The script to migrate a Mac as prestage-enrolled requires that the Mac
be reassigned to the destination Jamf first, ie in ASM/ABM.  The Mac
must be assigned to a Prestage Enrollment in the destination or the
script will exit with an error.

-   Add the script to the source Jamf
-   Add a policy to run the script
    -   Parameter 4: Source Jamf server, for using the API to remove MDM
    -   Parameter 5: Source Jamf api auth - "user:password" (without
        quotes) which has been base64-encoded
        -   The API account must have permissions to permissions to
            Create/Read/Update Computers, Flush MDM Commands, and send
            the Computer Unmanage command
    -   Parameter 6 (optional): Destination Jamf server, for using the
        API to check if the computer is assigned to a prestage
    -   Parameter 7 (optional): Destination Jamf api auth -
        "user:password" (without quotes) which has been base64-encoded
        -   The API account needs read-only access to computers and
            prestages only 

<!-- -->

-   Scope the policy to Macs you wish to migrate.  It's probably best to
    run it from Self Service rather than at check-in.

  
Edit the following variables in the script to customize the dialog
messages:

-   DIALOG_TITLE="ORGANIZATION NAME"
-   DIALOG_JAMF_DEST="the new Jamf server"
-   DIALOG_ORG_NAME="Company"
-   DIALOG_ASM_NAME="Company Name"

  
When the script runs, the user is prompted with:

<img src="attachments/540311553/540311555.png" draggable="false"
data-image-src="attachments/540311553/540311555.png"
data-unresolved-comment-count="0" data-linked-resource-id="540311555"
data-linked-resource-version="1" data-linked-resource-type="attachment"
data-linked-resource-default-alias="image-2024-5-9_20-55-2.png"
data-base-url="https://wikis.utexas.edu"
data-linked-resource-content-type="image/png"
data-linked-resource-container-id="540311553"
data-linked-resource-container-version="4" width="360" />

  

That dialog will disappear after 5 seconds however.  Then the user is
prompted with:

 MacOS \< 14:  
<img src="attachments/540311553/540311561.png" draggable="false"
data-image-src="attachments/540311553/540311561.png"
data-unresolved-comment-count="0" data-linked-resource-id="540311561"
data-linked-resource-version="1" data-linked-resource-type="attachment"
data-linked-resource-default-alias="image-2024-5-9_21-22-10.png"
data-base-url="https://wikis.utexas.edu"
data-linked-resource-content-type="image/png"
data-linked-resource-container-id="540311553"
data-linked-resource-container-version="4" width="360" />  
  
MacOS \>= 14  
  
<img src="attachments/540311553/540311564.png" draggable="false"
data-image-src="attachments/540311553/540311564.png"
data-unresolved-comment-count="0" data-linked-resource-id="540311564"
data-linked-resource-version="1" data-linked-resource-type="attachment"
data-linked-resource-default-alias="image-2024-5-9_21-27-2.png"
data-base-url="https://wikis.utexas.edu"
data-linked-resource-content-type="image/png"
data-linked-resource-container-id="540311553"
data-linked-resource-container-version="4" height="250" />  
  
At this point the MDM Profile has not been removed and the user is not
elevated to Admin.  However some basic inventory info from the source
Jamf has been saved to a plist (including EA values, which you can
customize) for use later (not done by the migration script).  
If destination Jamf api info was provided, checks on whether the Mac
exists in the destination Jamf and is assigned to a PreStage have been
done.

Once they click Continue, the MDM Profile is removed, and once it's
gone, the user is elevated to Admin, and the new MDM Profile is
installed using "profiles renew -type enrollment".  
  
On MacOS \< 14, the user must click the Device Enrollment notification,
then click Allow, and enter their password.  This notification often
seems to get hidden, so the script will periodically prompt (time values
at the top of the script) until it detects that the new profile is
installed & approved:

<img src="attachments/540311553/540311565.png" draggable="false"
data-image-src="attachments/540311553/540311565.png"
data-unresolved-comment-count="0" data-linked-resource-id="540311565"
data-linked-resource-version="1" data-linked-resource-type="attachment"
data-linked-resource-default-alias="image-2024-5-9_21-36-28.png"
data-base-url="https://wikis.utexas.edu"
data-linked-resource-content-type="image/png"
data-linked-resource-container-id="540311553"
data-linked-resource-container-version="4" width="360" />  
  
On MacOS \>= 14, the Device Enrollment screen will open, and the user
must click Enroll:  
  
  
<img src="attachments/540311553/540311566.png" draggable="false"
data-image-src="attachments/540311553/540311566.png"
data-unresolved-comment-count="0" data-linked-resource-id="540311566"
data-linked-resource-version="1" data-linked-resource-type="attachment"
data-linked-resource-default-alias="image-2024-5-9_21-49-31.png"
data-base-url="https://wikis.utexas.edu"
data-linked-resource-content-type="image/png"
data-linked-resource-container-id="540311553"
data-linked-resource-container-version="4" width="500" />  
  

Once the profile is installed, the user is demoted (if they were not
originally Admin) and they get a message that the migration is complete:

<img src="attachments/540311553/540311560.png" draggable="false"
data-image-src="attachments/540311553/540311560.png"
data-unresolved-comment-count="0" data-linked-resource-id="540311560"
data-linked-resource-version="1" data-linked-resource-type="attachment"
data-linked-resource-default-alias="image-2024-5-9_21-8-11.png"
data-base-url="https://wikis.utexas.edu"
data-linked-resource-content-type="image/png"
data-linked-resource-container-id="540311553"
data-linked-resource-container-version="4" width="380" />

  
                

  

## Attachments:

<img src="images/icons/bullet_blue.gif" width="8" height="8" />
[image-2024-5-9_20-55-2.png](attachments/540311553/540311555.png)
(image/png)  
<img src="images/icons/bullet_blue.gif" width="8" height="8" />
[image-2024-5-9_20-55-40.png](attachments/540311553/540311556.png)
(image/png)  
<img src="images/icons/bullet_blue.gif" width="8" height="8" />
[image-2024-5-9_20-56-14.png](attachments/540311553/540311557.png)
(image/png)  
<img src="images/icons/bullet_blue.gif" width="8" height="8" />
[image-2024-5-9_21-7-15.png](attachments/540311553/540311559.png)
(image/png)  
<img src="images/icons/bullet_blue.gif" width="8" height="8" />
[image-2024-5-9_21-8-11.png](attachments/540311553/540311560.png)
(image/png)  
<img src="images/icons/bullet_blue.gif" width="8" height="8" />
[image-2024-5-9_21-22-10.png](attachments/540311553/540311561.png)
(image/png)  
<img src="images/icons/bullet_blue.gif" width="8" height="8" />
[image-2024-5-9_21-22-54.png](attachments/540311553/540311562.png)
(image/png)  
<img src="images/icons/bullet_blue.gif" width="8" height="8" />
[image-2024-5-9_21-23-17.png](attachments/540311553/540311563.png)
(image/png)  
<img src="images/icons/bullet_blue.gif" width="8" height="8" />
[image-2024-5-9_21-27-2.png](attachments/540311553/540311564.png)
(image/png)  
<img src="images/icons/bullet_blue.gif" width="8" height="8" />
[image-2024-5-9_21-36-28.png](attachments/540311553/540311565.png)
(image/png)  
<img src="images/icons/bullet_blue.gif" width="8" height="8" />
[image-2024-5-9_21-49-31.png](attachments/540311553/540311566.png)
(image/png)  
