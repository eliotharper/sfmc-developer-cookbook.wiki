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
