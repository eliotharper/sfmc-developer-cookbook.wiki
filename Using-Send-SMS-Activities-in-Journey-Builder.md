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


