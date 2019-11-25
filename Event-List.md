# List of events
The event table is valid for R80, November 2019.  
The full list of events with variables passed could be found [here](https://www.portaone.com/docs/PortaSwitch_Interfaces.pdf#page=55)  
The source code array used for method calling - [here](https://github.com/pavlyuts/portabilling/blob/master/Events.php).  

|  Event  |  Desctription  |  Method Name  |
|------------|-----------|----------|
| Accessibility/Deleted  | Accessibility deleted  | accessibilityDeleted  |
| Accessibility/Inserted  | Accessibility inserted  | accessibilityInserted  |
| AccessPolicy/Changed  | Access Policy was updated  | accessPolicyChanged  |
| AccessPolicy/Phase/Changed  | Access Policy Phase was updated  | accessPolicyPhaseChanged  |
| AccessPolicy/Phase/Deleted  | Access Policy Phase was deleted  | accessPolicyPhaseDeleted  |
| AccessPolicy/Phase/New  | Access Policy Phase was created  | accessPolicyPhaseNew  |
| Account/AccessPolicy/Changed  | Access Policy was updated for an Account  | accountAccessPolicyChanged  |
| Account/ActivationDate/Changed  | Accounts.activation_date changed  | accountActivationDateChanged  |
| Account/Alias/Delete  | Account alias deleted  | accountAliasDelete  |
| Account/AvailableFundsAppear  | Account has topped up his balance  | accountAvailableFundsAppear  |
| Account/BalanceChanged  | Accounts.balance changed  | accountBalanceChanged  |
| Account/Blocked  | Accounts.blocked set to Y  | accountBlocked  |
| Account/CustomField/Changed  | Value of CustomField updated for Account  | accountCustomFieldChanged  |
| Account/Discount/Changed  | The discount of the account has been changed  | accountDiscountChanged  |
| Account/ExpirationDate/Changed  | Accounts.expiration_date changed  | accountExpirationDateChanged  |
| Account/FollowMe/Changed  | Updates in table Follow_Me for account  | accountFollowMeChanged  |
| Account/FollowMeNumber/Changed  | The Follow Me number for an account changed  | accountFollowMeNumberChanged  |
| Account/FollowMeNumber/Deleted  | The Follow Me number for an account deleted  | accountFollowMeNumberDeleted  |
| Account/FollowMeNumber/Inserted  | New Follow Me number added for an account  | accountFollowMeNumberInserted  |
| Account/Id/Changed  | Accounts.id changed  | accountIdChanged  |
| Account/IPDeviceAssignment  | Account has assigned or de-assigned IP Device from Inventory  | accountIPDeviceAssignment  |
| Account/New  | New account created  | accountNew  |
| Account/Password/Changed  | Accounts.password changed  | accountPasswordChanged  |
| Account/ProductAddon/Changed  | The Product Add-on for an account changed  | accountProductAddonChanged  |
| Account/ProductAddon/Deleted  | The Product Add-on for an account deleted  | accountProductAddonDeleted  |
| Account/ProductAddon/Inserted  | New Product Add-on added for an account  | accountProductAddonInserted  |
| Account/Product/Changed  | Account has changed i_product  | accountProductChanged  |
| Account/ServiceAttribute/Changed  | High level event - table Service_Attribute_Values updated  | accountServiceAttributeChanged  |
| Account/ServiceFlags/Changed  | Updated Accounts.service_flags  | accountServiceFlagsChanged  |
| Account/Service/Msg/QuotaExceeded  | Time period for Messaging service usage quota is over  | accountServiceMsgQuotaExceeded  |
| Account/Service/Netaccess/QuotaExceeded  | Time period for Netaccess service usage quota is over  | accountServiceNetaccessQuotaExceeded  |
| Account/ServicePassword/Changed  | Accounts.h323_password changed  | accountServicePasswordChanged  |
| Account/Service/QuotaAvailable  | Lower threshold of service usage quota crossed up  | accountServiceQuotaAvailable  |
| Account/Service/QuotaExceeded  | Time period for Messaging service usage quota is over  | accountServiceQuotaExceeded  |
| Account/SIMCardAssignment  | Account has assigned or de-assigned SIM Card from Inventory  | accountSIMCardAssignment  |
| Account/Status/Changed  | Accounts.bill_status changed or affected by Customers.bill_status  | accountStatusChanged  |
| Account/Status/Closed  | Accounts.bill_status set to C  | accountStatusClosed  |
| Account/Status/Exported  | Account was exported by Porter  | accountStatusExported  |
| Account/Status/Imported  | Account was imported by Porter  | accountStatusImported  |
| Account/Status/Suspend  | Customers.bill_status set to S  | accountStatusSuspend  |
| Account/Status/Unsuspend  | Customers.bill_status set to O  | accountStatusUnsuspend  |
| Account/Unblocked  | Accounts.blocked set to N  | accountUnblocked  |
| Account/ZeroAvailableFunds  | Accounts balance reached credit limit  | accountZeroAvailableFunds  |
| Connection/Changed  | A Vendor Connection was updated  | connectionChanged  |
| Connection/Deleted  | A Vendor Connection was deleted  | connectionDeleted  |
| Connection/New  | A new Vendor Connection was added  | connectionNew  |
| Customer/AvailableFundsAppear  | Customer has topped up his balance  | customerAvailableFundsAppear  |
| Customer/BalanceChanged  | Customers.balance changed  | customerBalanceChanged  |
| Customer/Blocked  | Customer.blocked set to Y  | customerBlocked  |
| Customer/CustomField/Changed  | Value of CustomField updated for Customer  | customerCustomFieldChanged  |
| Customer/Name/Changed  | Name changed for customer  | customerNameChanged  |
| Customer/New  | New customer created  | customerNew  |
| Customer/ServiceAttribute/Changed  | High level event - table Service_Attribute_Values updated  | customerServiceAttributeChanged  |
| Customer/ServiceFlags/Changed  | Updated Customers.service_flags  | customerServiceFlagsChanged  |
| CustomerSite/ServiceAttribute/Changed  | High level event - table Service_Attribute_Values updated  | customerSiteServiceAttributeChanged  |
| Customer/Status/Activated  | Customers.bill_status from D set to O  | customerStatusActivated  |
| Customer/Status/Changed  | Customers.bill_status changed  | customerStatusChanged  |
| Customer/Status/Closed  | Customer was closed  | customerStatusClosed  |
| Customer/Status/Deactivated  | Customers.bill_status from O set to D  | customerStatusDeactivated  |
| Customer/Status/Exported  | Customer was exported by Porter  | customerStatusExported  |
| Customer/Status/Imported  | Customer was imported by Porter  | customerStatusImported  |
| Customer/Status/Suspend  | Customers.bill_status set to S  | customerStatusSuspend  |
| Customer/Status/Unsuspend  | Customers.bill_status set to O  | customerStatusUnsuspend  |
| Customer/Unblocked  | Customer.blocked set to N  | customerUnblocked  |
| Customer/ZeroAvailableFunds  | Customers balance reached credit limit  | customerZeroAvailableFunds  |
| CustomField/Changed  | Value of CustomField updated  | customFieldChanged  |
| Custom/Jasper/CapReached  | External event received from Jasper Platform  | customJasperCapReached  |
| DID/Deleted  | DID Number was deleted  | DIDDeleted  |
| DID/New  | New DID Number created  | DIDNew  |
| DID/Status/Activated  | DID Number was activated  | DIDStatusActivated  |
| DID/Status/Assigned  | DID Number was assigned to a Customer  | DIDStatusAssigned  |
| DID/Status/Canceled  | DID Number was canceled  | DIDStatusCanceled  |
| DID/Status/Moved  | DID Number was moved to another installation  | DIDStatusMoved  |
| DID/Status/Unassigned  | DID Number was unassigned from a Customer  | DIDStatusUnassigned  |
| Invoice/Adjustments/Changed  | Invoice changed adjustments  | invoiceAdjustmentsChanged  |
| Invoice/AmountPaid/Changed  | Invoice changed amount paid  | invoiceAmountPaidChanged  |
| Invoice/New  | New invoice is generated  | invoiceNew  |
| Invoice/Status/Changed  | Invoice changed status  | invoiceStatusChanged  |
| IPDeviceProfile/New  | Created new UA_Profiles  | IPDeviceProfileNew  |
| PaymentTransaction/New  | E-commerce transaction is registered  | paymentTransactionNew  |
| PaymentTransaction/ResultCode/Changed  | Payment transaction changed result code  | paymentTransactionResultCodeChanged  |
| PaymentTransaction/Status/Changed  | Payment transaction changed status  | paymentTransactionStatusChanged  |
| Product/AccessPolicy/Changed  | Access Policy was updated for a Product  | productAccessPolicyChanged  |
| Product/Discount/Changed  | The discount of the product or the product add-on has been changed  | productDiscountChanged  |
| Product/ServiceAttribute/Changed  | High level event - table Service_Attribute_Values updated  | productServiceAttributeChanged  |
| ServiceAttribute/Changed  | Low level event - table Service_Attribute_Values updated  | serviceAttributeChanged  |
| Subscriber/Address/Changed  | Subscriber address changed  | subscriberAddressChanged  |
| Subscriber/ContactInfo/Changed  | Contact Information changed for account  | subscriberContactInfoChanged  |
| Subscriber/Name/Changed  | Subscriber name changed  | subscriberNameChanged  |
