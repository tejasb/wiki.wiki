API Dictionary for the Forgiveness Portal API

Document Status: DRAFT

This document gives overview for the API’s that are exposed by the forgiveness portal.

_Pre-requisites:_

Authorization: 
All the API’s require Authorization parameters that are needed to be passed in each of the API request. The below note specifies the details regarding the same

**For clients to authenticate, the token key should be included in the Authorization HTTP header. The key should be prefixed by the string literal 'Token', with white space separating the two strings. For example: Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b**
**Your system administrator can provide a token for you.**
**A Vendor Key is also required. A vendor key will only be provided after successfully developing your API in our sandbox. Vendor Key will be passed in the HTTP header as shown below. Vendor-Key: b4784996-c592-4794-b9fe-3c51e6acd49d**
**Please note that you must be  in order to use the API. Logged In Further documentation can be found on our GitHub Wiki Also, most endpoints allow for lookups using SBA Number. To do a lookup by SBA Number add  to the ?sba_number=xxx endpoint.**

Environment: All the forgiveness API’s are exposed in the Sandbox and Production environment

| Environment   | URL                                    |
| ------------- | -------------------------------------- |
| Sandbox       | [https://sandbox.ussbaforgiveness.com/](https://sandbox.ussbaforgiveness.com/)  |
| Production    | [https://app.ussbaforgiveness.com/](https://app.ussbaforgiveness.com/)          |

# 1. Get Document Types
====

The API is used to get the list of available document types in the SBA loan portal

## Request type: HTTPS

### API Endpoint:
> GET /api/ppp_loan_document_types/

Get Document Types Request
`json // No Body`






