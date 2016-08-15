## Overview
It's unfortunate that the [current documentation](https://help.marketingcloud.com/en/documentation/mobileconnect/configuring_mobileconnect_for_use_with_journey_builder/) on using the Send SMS Activity in Journey Builder is rather light and quite incomplete. In the meantime, I thought I'd share the procedural documentation to setup MobileConnect for use with Journey Builder and use the Send SMS Activity.

## Prerequisites

### Extension Manager
To enable the Send SMS Activity in Journey Builder, the MobileConnect application will need to be enabled in your Marketing Cloud account; contact your account manager if you require a license for these applications.

Once enabled, 'JourneyBuilder MobileConnect' will appear as an extension in the Marketing Cloud Extension Manager application. To enable MobileConnect for Journey Builder, select **Marketing Cloud Extension Manager** from the **Platform** menu in Marketing Cloud, then click on the Manage button to assign permissions to account users for the extension. If you don't have permission to access this page or menu, contact your Marketing Cloud Administrator.

### Configuring MobileConnect Messages
While MobileConnect offers many different message templates, only Outbound templates can be used in conjunction with Send SMS Activities in Journey Builder.

When creating the Outbound message, set the **Send Method** to **Interaction** in order for the message to be available within a Journey Builder Interaction.

> **Tip:** if the 'Interaction' option isn't available, then open a support case as this indicates MobileConnect has not been provisioned correctly.

## Create MobileConnect List
While Contact Builder enables the creation of Contact Records and configuration of a Contact data model (through linked Attribute Sets), when sending SMS messages from Journey Builder, you still need to create a MobileConnect list; you can't simply use a phone number field from an Event Source Data Extension. In short, any Contacts that are being injected into an Interaction also need to be available within a MobileConnect list if you intend to send them SMS messages using the Send SMS Activity.

1. From the MobileConnect Overview page, select **Import File** from the **Add Contacts** menu in the Contacts panel (located in the top right hand corner).
2. Select the 'To a New Standard List' option
3. In the Import Contacts page, don't choose a file to upload, instead, click the `Skip Upload »` link.
4. Give your list a name in the Save As modal dialog, for example, 'Welcome Program' and leave the format as 'Standard' then click Save

### Create Import Definition
Next we need to create an Import Definition to Import Contact Data (most likely from your Event Source Data Extension) into the MobileConnect List you created earlier. 

1. From the MobileConnect Overview page, select **Import Definitions** from the **Manage** menu in the Contacts panel (located in the top right hand corner).
2. Click the **Create** button in the top right corner
3. In the Target Destination modal dialog, select the 'Import into a List' option then click **OK**.
4. In the Reference File panel, select **From Existing Data Extension** from the menu and browse to the Data Extension containing your mobile subscriber data.
5. In **Destination List**, select the MobileConnect list that you created earlier, agree to the Opt-in Policy and click Done
6. Click Next
7. Map the fields in your Data Extension to the MobileConnect list. Note that Contact Key, Mobile Number and Locale are required fields. If you don't have a Locale field in your Data Extension, you will need to create one. Refer to the [ISO 3166-1 alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) list of country codes.
8. Click Next
9. Enter a name in the **Definition Name** field
10. Select the short code or long code in the **code** menu
11. Select the associated keyword in the **keyword** menu
12. Click Next and Finish

> Note: as an alternative to creating a MobileConnect list and setting the Import Definition to import into the list, you can choose to import directly into your 'All Contacts - Mobile' list, depending how you prefer to manage your data.

## Automation
Once you've created your Import Definition, you can schedule the import to run from Automation Studio as part of an Automation by dragging an Import Mobile Contacts Activity to the Automation Canvas and selecting the Import Activity you created earlier.

You would typically run this Activity prior to a Fire Event Activity (when the Contacts are injected into an Interaction).