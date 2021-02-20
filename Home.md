# Welcome to the KAKY wiki!

KAKY is a super-simple chore tracking application intended for use by my children; **Ka**yla and **Ky**le. The gist is to allow work (chores) to be ordered, invoiced, and payment to be recorded. The workers (i.e. kids) can split or reassign chores. 

# Users and Entitlements
Users can be assigned to more than one entitlement.

## Entitlements
* AssignWork - Allows the user to assign work to another user
* AcceptWork - Allows the user to accept (or reject) work requests
* ReassignWork - Allows the user to reassign work to another user (who has the AcceptWork entitlement)
* InvoiceForSelf - Allows the user to invoice the requestor for the work assigned to them
* InvoiceForOther - Allows the user to invoice another user for work done by another user
* MarkInvoicePaidForSelf - Allows the user to mark their own invoices as paid
* MarkInvoicePaidForOther - Allows the user to mark another users invoice as paid
* ManageWorkItems - Allows the user to create, edit, or deactivate the work items in the system
* ManageUsers - Allows the user to edit other user's metadata/profile information

# Work Request Status
Work requests have different status depending on where it is in the flow. Work requests cannot be re-opened once closed or cancelled. 

* open - The work request is waiting on the selected user to either accept or reject the work request.
* closed - The work request has been completed, typically by the user getting paid. Only the worker can close a request.
* cancelled - The work request was cancelled and no longer valid. Only the submitter can cancel a request.
* rejected - The user has rejected the work request. The submitted can choose to edit the request and resubmit (moving back to the open status) or cancel the request.
* working - The user has accepted the work request and is working on the item requested.
* waiting_for_payment - The user has completed the work and submitted an invoice to the requestor.
* paid - The requestor has paid the invoice. Only the requestor can set a work request to the paid status.

![Work Request Status Flow](https://github.com/brandon-lind/kaky/blob/master/Docs/kaky-1-pager.jpg?raw=true)