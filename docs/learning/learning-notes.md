# Learning Notes

## Purpose

This document serves as the centralized repository for learning activities, research findings, observations, platform exploration notes, and knowledge-development efforts completed throughout the current Microsoft 365 Developer Sandbox renewal cycle.

New learning entries should be appended chronologically to preserve historical context and learning progression.

---

## Entries

### October 2026

*No entries recorded yet.*

---


## November 23, 2026 – Learning Recovery and Knowledge Refresh (Phase 6)

### Overview

A learning recovery review was conducted following an extended period of reduced Microsoft 365 Developer Sandbox activity.

The purpose of the review was to identify learning opportunities, reinforce the value of continuous knowledge development, and establish a practical approach for resuming learning activities during the remainder of the renewal cycle.

### Learning Observations

Several important observations were identified during the first half of the renewal cycle.

#### Learning Continues During Reduced Activity

Although dedicated Sandbox activities were reduced during multiple periods, learning continued through:

- Documentation reviews
- Activity assessments
- Repository maintenance
- Technology observations
- Renewal-cycle evaluations

Learning was not limited to implementation activities alone.

#### Documentation Creates Long-Term Value

The documentation structure established early in the cycle continued to provide value during periods of interruption.

Organized records improved visibility into:

- Activity history
- Lessons learned
- Planning decisions
- Observation outcomes

#### Sustainable Learning Improves Retention

The cycle demonstrated that sustainable learning habits are more effective than attempting to maintain high levels of activity during every period of the cycle.

Consistent participation remains more valuable than short-term bursts of activity.

### Knowledge Refresh Topics

Areas identified for continued learning include:

- Microsoft 365 platform capabilities
- Developer Sandbox observations
- Documentation methodologies
- Knowledge-management practices
- Activity-tracking improvements
- Process-review techniques

### Learning Strategy Moving Forward

The following approach will continue to be used:

- Learn continuously
- Document findings
- Record observations
- Review lessons learned
- Apply improvements incrementally

The objective is to develop long-term knowledge rather than accumulate activity volume.

### Key Reminder

Learning should remain practical, sustainable, and aligned with actual participation.

Periods of reduced activity do not eliminate learning opportunities and should not be viewed as setbacks when knowledge development continues through observation, review, and documentation.

### Conclusion

The current renewal cycle continues to provide valuable learning opportunities.

Future learning efforts will focus on consistent participation, knowledge preservation, and continuous improvement while maintaining alignment with the repository philosophy of documenting reality rather than perfection.

---


## November 25, 2026 – Learning Recovery and Continuous Learning Assessment (Phase 3)

### Overview

A learning assessment was conducted to evaluate knowledge development progress and identify practical learning opportunities for the remainder of the current Microsoft 365 Developer Sandbox renewal cycle.

The review focused on understanding how learning continued throughout periods of reduced activity and establishing a sustainable approach for future learning efforts.

### Learning Assessment

Current observations indicate that learning activities continued through multiple forms of participation, including:

- Documentation reviews
- Repository maintenance
- Observation activities
- Knowledge-development reviews
- Process-improvement evaluations
- Renewal-cycle assessments

Learning continued despite fluctuations in activity volume.

### Key Learning Observations

#### Observation 1 – Learning Is Not Limited to Implementation Activities

The current cycle demonstrated that learning can occur through:

- Observation
- Evaluation
- Documentation
- Review activities
- Knowledge-development efforts

Meaningful learning opportunities remain available even during periods when implementation activities are reduced.

#### Observation 2 – Documentation Supports Knowledge Retention

Maintaining documentation records improved visibility into:

- Activity history
- Lessons learned
- Planning decisions
- Process improvements

Documentation continues to support long-term knowledge preservation.

#### Observation 3 – Sustainable Learning Produces Better Results

The cycle reinforced the importance of maintaining a sustainable learning pace.

Learning activities should remain realistic and aligned with actual availability rather than attempting to achieve maximum activity levels at all times.

### Learning Opportunities for the Remaining Cycle

Future learning efforts may focus on:

- Microsoft 365 platform capabilities
- Developer Sandbox observations
- Documentation methodologies
- Knowledge-management practices
- Process-improvement techniques
- Platform evaluation activities

### Continuous Learning Strategy

The following approach will continue throughout the remainder of the cycle:

- Learn continuously
- Document findings
- Review observations
- Capture lessons learned
- Apply improvements incrementally

### Conclusion

The review confirmed that learning remains an active component of the renewal cycle.

Future efforts should prioritize sustainable participation, practical learning opportunities, and consistent knowledge development while maintaining alignment with repository objectives.

---


## November 26, 2026 – Microsoft Graph Foundations (Phase 1)

### Overview

The first phase of Microsoft Graph learning focused on understanding the purpose and importance of Microsoft Graph within the Microsoft 365 ecosystem.

### Key Findings

Microsoft Graph serves as Microsoft's unified API platform that provides access to data, resources, and services across Microsoft 365.

Rather than interacting with individual Microsoft 365 services separately, Microsoft Graph provides a centralized interface that allows applications, automation tools, and administrators to access information through a common framework.

### Observations

Microsoft Graph can provide access to:

- User information
- Group information
- Licensing information
- Exchange Online resources
- Entra ID resources
- Calendar and mail data
- Other Microsoft 365 services

### Learning Outcome

Microsoft Graph acts as a unified gateway to Microsoft 365 services and provides a foundation for automation, reporting, and administrative activities.

Current Microsoft Graph learning activities remain possible even without access to SharePoint and OneDrive services.

---


## November 28, 2026 – Microsoft Graph Explorer Introduction (Phase 2)

### Overview

The second phase of Microsoft Graph learning focused on understanding Microsoft Graph Explorer and its role within the Microsoft Graph ecosystem.

### Key Findings

Microsoft Graph Explorer is a web-based tool that allows Microsoft Graph requests to be tested, reviewed, and explored without requiring custom application development.

Graph Explorer provides a practical environment for learning Microsoft Graph APIs and understanding how Microsoft 365 data can be accessed through Graph requests.

### Observations

Microsoft Graph Explorer can be used to:

- Test Microsoft Graph requests
- Review Graph responses
- Explore Microsoft 365 data structures
- Learn API syntax
- Understand Graph permissions and access models

### Learning Outcome

Microsoft Graph Explorer serves as a learning and testing platform that helps users understand Microsoft Graph capabilities before progressing to automation, PowerShell, application development, and advanced Graph activities.

---


## December 09, 2026 – Microsoft Graph Explorer Practical Exploration (Phase 3)

### Overview

A practical Microsoft Graph Explorer learning session was conducted to explore Microsoft Graph API functionality within the current Microsoft 365 Developer Sandbox environment.

The session focused on executing read-only API requests, examining JSON responses, and understanding how Microsoft Graph retrieves user information and extended profile data.

### Activities Completed

- Accessed Microsoft Graph Explorer
- Authenticated using the Developer Sandbox account
- Retrieved basic user information through Microsoft Graph
- Explored extended user profile information using the Microsoft Graph Beta API
- Reviewed JSON response structures
- Identified available profile properties and collections
- Observed how Microsoft Graph represents account and organizational information
- Reviewed differences between populated, empty, and null response properties

### Microsoft Graph Requests Explored

#### Basic User Information

GET https://graph.microsoft.com/v1.0/me

The request returned basic information associated with the authenticated user account.

#### Extended User Profile

GET https://graph.microsoft.com/beta/me/profile

The request returned additional profile information, including account metadata, email properties, organizational information, language preferences, and optional profile collections.

### Key Learning Observations

#### Observation 1 – Microsoft Graph API Accessibility

Microsoft Graph Explorer successfully retrieved user information from the Developer Sandbox environment.

This demonstrated that basic Microsoft Graph learning and testing activities remain possible using currently available Sandbox capabilities.

#### Observation 2 – JSON Response Structure

Microsoft Graph responses use JSON to represent resources and their properties.

The responses contained:

- String values
- Arrays
- Nested objects
- Null properties
- Metadata annotations

#### Observation 3 – Microsoft Graph API Versions

The session explored two Microsoft Graph API versions:

- v1.0 – Generally available API endpoints
- beta – Preview API endpoints that may change

Beta APIs are useful for learning and experimentation but should not be assumed to have production-level stability.

#### Observation 4 – Optional Profile Information

Several profile collections returned empty arrays.

These results indicate that no entries were returned for those collections and do not necessarily represent API errors.

#### Observation 5 – Data Privacy

Microsoft Graph responses may contain account identifiers, organizational relationships, email addresses, and other internal metadata.

Public documentation should summarize technical findings without exposing complete tenant-specific API

---


## December 10, 2026 – Microsoft Graph Query Parameters (Phase 4)

### Overview

A practical Microsoft Graph Explorer learning session was conducted to understand how query parameters control the properties returned by Microsoft Graph API requests.

The session focused on using the $select query parameter to retrieve specific user properties through authenticated, read-only requests.

### Activities Completed

- Accessed Microsoft Graph Explorer
- Used the Microsoft Graph v1.0 API
- Executed two read-only user-profile queries
- Applied the $select query parameter
- Compared responses containing different sets of properties
- Reviewed JSON response structures
- Confirmed successful HTTP 200 responses
- Documented the behavior of selected user properties

### Microsoft Graph Requests Explored

#### Query 1 – Basic Property Selection

GET https://graph.microsoft.com/v1.0/me?$select=displayName,userPrincipalName

Result:

- HTTP Status: 200 OK
- Response Time: 387 ms
- Requested Properties: 2
- Outcome: Successful

The response returned the requested displayName and userPrincipalName properties.

#### Query 2 – Expanded Property Selection

GET https://graph.microsoft.com/v1.0/me?$select=id,displayName,userPrincipalName,mail

Result:

- HTTP Status: 200 OK
- Response Time: 462 ms
- Requested Properties: 4
- Outcome: Successful

The response returned the requested id, displayName, userPrincipalName, and mail properties.

### Key Learning Observations

#### Observation 1 – Property Selection

The $select query parameter allows specific properties to be requested from a Microsoft Graph resource.

This helps applications retrieve relevant information without requesting unnecessary properties.

#### Observation 2 – Response Customization

The first request returned two selected user properties.

The second request expanded the selection to four properties.

This demonstrated how modifying the $select parameter changes the information included in the response.

#### Observation 3 – JSON Response Structure

Both responses contained:

- OData metadata
- Requested user properties
- Property values returned by Microsoft Graph

#### Observation 4 – Read-Only API Execution

Both requests used the HTTP GET method.

No user accounts, permissions, or Microsoft 365 resources were modified during the session.

#### Observation 5 – Data Privacy

The API responses contained account-specific information.

Public documentation records the technical results without exposing actual user identifiers, email addresses, or tenant-specific values.

### Learning Outcome

The session successfully demonstrated practical usage of the Microsoft Graph $select query parameter.

Two authenticated requests returned HTTP 200 OK responses and confirmed that selected user properties could be retrieved through Microsoft Graph Explorer.

This activity strengthened understanding of query construction, response customization, and JSON interpretation.

### Next Learning Direction

Future learning activities may explore:

- Additional Microsoft Graph query parameters
- User collections
- Basic filtering
- Response pagination
- Permission requirements

Future activities will continue through gradual, read-only exploration before progressing to more advanced development exercises.

---


## December 14, 2026 – Microsoft Graph User Collection Query Parameters (Phase 5)

### Overview

A practical Microsoft Graph Explorer learning session was conducted to explore user collection queries and understand how multiple query parameters can be combined to control API responses.

The session focused on the $top and $select query parameters using authenticated, read-only Microsoft Graph v1.0 requests.

### Activities Completed

- Accessed Microsoft Graph Explorer
- Executed two read-only user collection queries
- Explored the $top query parameter
- Combined $top and $select within a single request
- Reviewed JSON response structures
- Compared default and selected user properties
- Examined OData metadata
- Documented practical learning outcomes

### Microsoft Graph Requests Explored

#### Phase 5.1 – User Collection with $top

GET https://graph.microsoft.com/v1.0/users?$top=5

Result:

- Requested Maximum: 5 user records
- Records Returned: 3
- Response Format: JSON
- Outcome: Successful

The response returned three user records containing default user properties.

This demonstrated that $top specifies the maximum number of records requested rather than guaranteeing that the requested number will be returned.

#### Phase 5.2 – Combining $top and $select

GET https://graph.microsoft.com/v1.0/users?$top=5&$select=displayName,userPrincipalName

Result:

- Requested Maximum: 5 user records
- Records Returned: 3
- Selected Properties: 2
- Response Format: JSON
- Outcome: Successful

The response returned three user records containing the requested displayName and userPrincipalName properties.

### Key Learning Observations

#### Observation 1 – Limiting Collection Results

The $top query parameter allows a request to specify the maximum number of records to retrieve.

The actual number returned may be lower than the requested maximum.

#### Observation 2 – Combining Query Parameters

Microsoft Graph supports combining query parameters within a single request.

The $top parameter controls the requested number of records, while $select determines which properties are included.

#### Observation 3 – Response Structure

User collection responses contain a value array representing the returned user records.

The responses also include OData metadata describing the resource and selected properties.

#### Observation 4 – Default and Selected Properties

The first request returned default user properties.

The second request returned only the two explicitly selected properties.

This demonstrated how query construction affects the information included in API responses.

#### Observation 5 – Read-Only Exploration

Both requests used the HTTP GET method.

No user accounts, permissions, organizational settings, or Microsoft 365 resources were modified during the session.

#### Observation 6 – Privacy-Conscious Documentation

The API responses contained account-specific information.

Public documentation records the technical findings without exposing actual user identifiers, email addresses, phone numbers, or tenant-specific values.

### Learning Outcome

The session successfully demonstrated practical usage of the Microsoft Graph $top query parameter and its combination with $select.

The activity strengthened understanding of user collection queries, response customization, JSON interpretation, and efficient retrieval of selected information.

### Next Learning Direction

Future Microsoft Graph activities may explore:

- Additional query parameters
- User collection filtering
- Sorting query results
- Pagination concepts
- Permission requirements
- Structured reporting opportunities

Future learning will continue through gradual, read-only API exploration.

---


## December 16, 2026 – Microsoft Graph Filtering Queries (Phase 6)

### Overview

A practical Microsoft Graph Explorer learning session was conducted to explore the $filter query parameter and understand how conditional expressions can be used to retrieve matching user records.

The session focused on comparing enabled and disabled user accounts through authenticated, read-only Microsoft Graph v1.0 requests.

### Activities Completed

- Accessed Microsoft Graph Explorer
- Executed two read-only user collection queries
- Applied the $filter query parameter
- Explored the accountEnabled property
- Compared enabled and disabled account filtering
- Combined $filter and $select query parameters
- Reviewed JSON response structures
- Examined successful responses with and without matching records
- Documented practical learning outcomes

### Microsoft Graph Requests Explored

#### Phase 6.1 – Filtering Enabled User Accounts

GET https://graph.microsoft.com/v1.0/users?$filter=accountEnabled eq true&$select=displayName,accountEnabled

Result:

- HTTP Status: 200 OK
- Response Time: 464 ms
- Records Returned: 3
- Filter Condition: accountEnabled eq true
- Outcome: Successful

The response returned three user records with accountEnabled set to true.

This demonstrated how the $filter parameter can retrieve records matching a specified condition.

#### Phase 6.2 – Filtering Disabled User Accounts

GET https://graph.microsoft.com/v1.0/users?$filter=accountEnabled eq false&$select=displayName,accountEnabled

Result:

- HTTP Status: 200 OK
- Response Time: 622 ms
- Records Returned: 0
- Filter Condition: accountEnabled eq false
- Outcome: Successful

The response returned an empty value array, indicating that no matching disabled user records were returned in the response.

### Key Learning Observations

#### Observation 1 – Conditional Filtering

The $filter query parameter allows Microsoft Graph requests to retrieve resources that match specified conditions.

The eq operator represents an equality comparison.

#### Observation 2 – Boolean Properties

The accountEnabled property uses Boolean values:

- true – Account is enabled
- false – Account is disabled

These values can be used in filtering expressions.

#### Observation 3 – Combining Query Parameters

The session demonstrated that $filter and $select can be combined within a single request.

The $filter parameter determines which records match the condition, while $select determines which properties are returned.

#### Observation 4 – Successful Empty Responses

A successful HTTP 200 response may contain an empty value array.

This indicates that no matching records were returned and does not automatically represent an API error.

#### Observation 5 – Response Interpretation

The first request returned three matching enabled user records.

The second request returned no matching disabled user records.

These results describe the responses observed during the session and do not establish the complete account inventory of the tenant.

#### Observation 6 – Read-Only Exploration

Both requests used the HTTP GET method.

No user accounts, account statuses, permissions, or Microsoft 365 resources were modified.

#### Observation 7 – Privacy-Conscious Documentation

The API responses contained account-related information.

Public documentation records the technical findings without exposing actual usernames, email addresses, identifiers, or other tenant-specific values.

### Learning Outcome

The session successfully demonstrated practical usage of the Microsoft Graph $filter query parameter.

Two authenticated requests returned HTTP 200 OK responses and demonstrated the difference between successful queries containing matching records and successful queries returning empty collections.

The activity strengthened understanding of conditional filtering, Boolean properties, query parameter combinations, and JSON response interpretation.

### Next Learning Direction

Future Microsoft Graph activities may explore:

- Additional filtering conditions
- Comparison operators
- Sorting query results
- Pagination concepts
- Permission requirements
- Structured reporting opportunities

Future learning will continue through gradual, read-only Microsoft Graph exploration.

---


## December 18, 2026 – Microsoft Graph Sorting, Counting, and Advanced Query Troubleshooting (Phases 7–8)

### Overview

A practical Microsoft Graph Explorer learning session was conducted to explore user collection sorting, record counting, and advanced query requirements.

The session focused on using the $orderby query parameter, retrieving user collection counts, and troubleshooting an API request error caused by a missing HTTP request header.

All exercises were performed using authenticated, read-only Microsoft Graph v1.0 requests.

### Activities Completed

- Accessed Microsoft Graph Explorer
- Executed ascending and descending user sorting queries
- Applied the $orderby query parameter
- Combined $orderby and $select
- Reviewed sorted JSON responses
- Explored the /users/$count endpoint
- Encountered and investigated an HTTP 400 error
- Identified a missing request header
- Added the required ConsistencyLevel header
- Successfully executed the corrected count request
- Reviewed the difference between JSON collection responses and numeric count responses

### Microsoft Graph Requests Explored

#### Phase 7.1 – Ascending User Sorting

GET https://graph.microsoft.com/v1.0/users?$orderby=displayName asc&$select=displayName

Result:

- HTTP Status: 200 OK
- Response Time: 551 ms
- Records Returned: 3
- Sorting Direction: Ascending
- Outcome: Successful

The response returned three user records sorted alphabetically by displayName.

#### Phase 7.2 – Descending User Sorting

GET https://graph.microsoft.com/v1.0/users?$orderby=displayName desc&$select=displayName

Result:

- HTTP Status: 200 OK
- Response Time: 1,714 ms
- Records Returned: 3
- Sorting Direction: Descending
- Outcome: Successful

The response returned three user records sorted in reverse alphabetical order.

#### Phase 8.1 – User Collection Count

GET https://graph.microsoft.com/v1.0/users/$count

Initial Result:

- HTTP Status: 400 Bad Request
- Error Code: Request_UnsupportedQuery
- Cause: Missing ConsistencyLevel request header
- Outcome: Request unsuccessful

The initial request returned an error indicating that the raw count operation required the ConsistencyLevel: eventual header.

### Troubleshooting and Resolution

The request was reviewed to identify the cause of the error.

The following HTTP request header was added:

Header Name: ConsistencyLevel
Header Value: eventual

The same request was executed again.

Corrected Result:

- HTTP Status: 200 OK
- Response Time: 893 ms
- Returned Count: 3
- Outcome: Successful

The corrected request returned a numeric count rather than a JSON user collection.

### Key Learning Observations

#### Observation 1 – Sorting User Collections

The $orderby query parameter controls the sorting order of returned resources.

The asc keyword specifies ascending order, while desc specifies descending order.

#### Observation 2 – Combining Query Parameters

The $orderby and $select query parameters can be combined to control both sorting and returned properties.

#### Observation 3 – Counting Resources

The /users/$count endpoint returns a numeric count of user resources.

Unlike collection queries, the raw count response does not contain a JSON value array.

#### Observation 4 – Advanced Query Requirements

Certain Microsoft Graph directory queries require additional HTTP request headers.

The ConsistencyLevel: eventual header was necessary for the raw user count request performed during this session.

#### Observation 5 – Error Interpretation

The initial HTTP 400 response provided a specific error code and explanation.

Reviewing the error message allowed the missing header requirement to be identified and corrected.

#### Observation 6 – Eventual Consistency

The eventual consistency setting allows supported advanced queries to use an index that may not immediately reflect recent directory changes.

Returned counts should therefore be interpreted with this behavior in mind.

#### Observation 7 – Read-Only Exploration

All requests used the HTTP GET method.

No user accounts, permissions, organizational settings, or Microsoft 365 resources were modified during the session.

#### Observation 8 – Privacy-Conscious Documentation

The API responses contained account-related information.

Public documentation records the technical findings without exposing actual usernames, email addresses, account identifiers, or tenant-specific values.

### Learning Outcome

The session successfully demonstrated Microsoft Graph user collection sorting, resource counting, and practical API troubleshooting.

The activity reinforced the importance of understanding query parameters, HTTP request headers, API error messages, and response formats.

Resolving the initial count request error provided valuable experience in diagnosing and correcting Microsoft Graph request configuration issues.

### Next Learning Direction

Future Microsoft Graph activities may explore:

- Additional advanced query parameters
- Filtering and sorting combinations
- Pagination concepts
- Permission requirements
- Structured user inventory reporting
- Read-only Microsoft Graph application development

Future learning will continue through gradual, practical API exploration.

---


## December 21, 2026 – Microsoft Graph Pagination and Continuation Links (Phase 9)

### Overview

A practical Microsoft Graph Explorer learning session was conducted to explore pagination and understand how Microsoft Graph retrieves collection results across multiple response pages.

The session focused on using the $top query parameter, following @odata.nextLink continuation URLs, and observing how Microsoft Graph manages pagination through $skiptoken values.

All exercises were performed using authenticated, read-only Microsoft Graph v1.0 requests.

### Activities Completed

- Accessed Microsoft Graph Explorer
- Executed a user collection query with a one-record page limit
- Retrieved the first page of user results
- Identified the @odata.nextLink property
- Examined the continuation URL containing a $skiptoken
- Followed the continuation link to retrieve the second page
- Followed another continuation link to retrieve the third page
- Observed the absence of @odata.nextLink on the final page
- Reviewed JSON response structures and OData metadata
- Documented practical pagination learning outcomes

### Microsoft Graph Request Explored

#### Phase 9.1 – Initial User Collection Request

GET https://graph.microsoft.com/v1.0/users?$top=1&$select=displayName

Result:

- HTTP Status: 200 OK
- Response Time: 405 ms
- Records Returned: 1
- @odata.nextLink: Present
- Outcome: Successful

The response returned one user record and included a continuation URL for retrieving additional results.

#### Phase 9.2 – Second Page Retrieval

The @odata.nextLink returned by the first request was followed using Microsoft Graph Explorer.

Result:

- HTTP Status: 200 OK
- Response Time: 534 ms
- Records Returned: 1
- @odata.nextLink: Present
- Outcome: Successful

The response returned another user record and provided an additional continuation URL.

#### Phase 9.3 – Final Page Retrieval

The @odata.nextLink returned by the second response was followed.

Result:

- HTTP Status: 200 OK
- Response Time: 586 ms
- Records Returned: 1
- @odata.nextLink: Not Present
- Outcome: Successful

The response returned the final user record for the query without providing another continuation URL.

### Key Learning Observations

#### Observation 1 – Pagination Behavior

Microsoft Graph can return collection results across multiple response pages.

Pagination allows applications to retrieve data incrementally rather than receiving an entire collection in one response.

#### Observation 2 – Continuation Links

The @odata.nextLink property provides a URL that can be used to retrieve the next page of results.

Applications should follow the continuation URL returned by Microsoft Graph rather than manually constructing pagination tokens.

#### Observation 3 – Skip Tokens

The $skiptoken value is used by Microsoft Graph to maintain pagination state.

The token should be treated as an opaque value and should not be manually modified.

#### Observation 4 – Final Page Identification

The final response did not contain @odata.nextLink.

This indicated that no additional pages were available for the current query.

#### Observation 5 – Response Structure

Each page returned a JSON response containing:

- OData metadata
- A value array
- One user record
- An optional continuation URL

#### Observation 6 – Read-Only API Exploration

All requests used the HTTP GET method.

No user accounts, permissions, organizational settings, or Microsoft 365 resources were modified during the session.

#### Observation 7 – Privacy-Conscious Documentation

The API responses contained account-specific information.

Public documentation records query behavior and technical findings without exposing actual usernames, email addresses, account identifiers, or pagination token values.

### Learning Outcome

The session successfully demonstrated Microsoft Graph pagination through three sequential API responses.

The activity provided practical experience in identifying continuation links, following pagination URLs, interpreting response structures, and determining when a collection retrieval sequence is complete.

This learning establishes a foundation for future Microsoft Graph reporting, automation, and application-development activities involving larger data collections.

### Next Learning Direction

Future Microsoft Graph activities may explore:

- Pagination with additional query parameters
- Collection filtering and sorting combinations
- Larger result sets
- Query response handling
- Permission requirements
- Structured reporting and automation

Future learning will continue through gradual, read-only Microsoft Graph exploration.

---


## December 22, 2026 – Microsoft Graph User Inventory Query Development and Troubleshooting (Phase 10)

### Overview

A practical Microsoft Graph Explorer development session was conducted to explore structured user inventory queries and evaluate the behavior of combined Microsoft Graph query parameters.

The session focused on retrieving selected user properties, filtering enabled accounts, sorting user records, and obtaining collection counts.

The activity also included troubleshooting HTTP 400 errors encountered when combining certain query parameters.

All exercises were performed using authenticated, read-only Microsoft Graph v1.0 requests.

### Activities Completed

- Accessed Microsoft Graph Explorer
- Executed a structured user inventory query
- Retrieved selected user properties
- Applied ascending sorting
- Combined filtering, property selection, and sorting
- Encountered HTTP 400 Request_UnsupportedQuery errors
- Reviewed error messages and request configurations
- Applied advanced query parameters
- Verified the ConsistencyLevel request header
- Isolated query components through controlled testing
- Successfully executed filtering and property selection
- Successfully combined filtering, selection, and counting
- Documented successful results and unresolved query behavior

### Microsoft Graph Requests Explored

#### Phase 10.1 – Structured User Inventory

GET https://graph.microsoft.com/v1.0/users?$select=displayName,userPrincipalName,accountEnabled&$orderby=displayName asc

Result:

- HTTP Status: 200 OK
- Response Time: 407 ms
- Records Returned: 3
- Selected Properties: 3
- Sorting Direction: Ascending
- Outcome: Successful

The response returned three user records containing selected properties, sorted alphabetically by displayName.

#### Phase 10.2 – Combined Filtering and Sorting

GET https://graph.microsoft.com/v1.0/users?$filter=accountEnabled eq true&$select=displayName,userPrincipalName,accountEnabled&$orderby=displayName asc

Initial Result:

- HTTP Status: 400 Bad Request
- Error Code: Request_UnsupportedQuery
- Error Message: Sorting not supported for current query
- Outcome: Unsuccessful

An advanced query variation was also tested by adding:

$count=true

and the request header:

ConsistencyLevel: eventual

The request continued to return HTTP 400 with the same sorting-related error.

### Troubleshooting Activities

To isolate the issue, the combined query was simplified through controlled testing.

#### Test 1 – Filtering and Property Selection

GET https://graph.microsoft.com/v1.0/users?$filter=accountEnabled eq true&$select=displayName,accountEnabled

Result:

- HTTP Status: 200 OK
- Response Time: 520 ms
- Records Returned: 3
- Outcome: Successful

The response returned three enabled user records.

#### Test 2 – Filtering, Selection, and Counting

GET https://graph.microsoft.com/v1.0/users?$filter=accountEnabled eq true&$select=displayName,accountEnabled&$count=true

Request Header:

ConsistencyLevel: eventual

Result:

- HTTP Status: 200 OK
- Response Time: 484 ms
- @odata.count: 3
- Records Returned: 3
- Outcome: Successful

The response successfully returned the matching records and collection count.

### Key Learning Observations

#### Observation 1 – Structured Inventory Queries

Microsoft Graph can retrieve selected user properties in a structured collection response.

The $select and $orderby parameters were successfully combined during the initial inventory query.

#### Observation 2 – Query Combination Behavior

The combined filtering and sorting request returned HTTP 400.

The error persisted after adding advanced query parameters and the ConsistencyLevel header.

The exact cause of the sorting limitation remains unresolved.

#### Observation 3 – Controlled Troubleshooting

Removing query components and testing them separately helped identify combinations that worked successfully.

This approach reduced assumptions and provided clearer evidence about request behavior.

#### Observation 4 – Advanced Query Requirements

The ConsistencyLevel: eventual header and $count=true parameter were successfully used with filtering and property selection.

These settings support certain advanced Microsoft Graph directory queries.

#### Observation 5 – Response Interpretation

Successful requests returned JSON collections containing matching user records.

The count-enabled request also returned an @odata.count property.

#### Observation 6 – Read-Only Exploration

All requests used the HTTP GET method.

No user accounts, permissions, organizational settings, or Microsoft 365 resources were modified.

#### Observation 7 – Privacy-Conscious Documentation

The API responses contained account-specific information.

Public documentation records technical findings without exposing actual usernames, email addresses, account identifiers, or tenant-specific values.

### Learning Outcome

The session successfully demonstrated structured Microsoft Graph user inventory retrieval, filtering, property selection, counting, and practical API troubleshooting.

The combined filtering and sorting behavior remains unresolved and may require further investigation during a future learning session.

The activity reinforced the importance of controlled testing, error interpretation, and documenting both successful and unsuccessful API requests.

### Next Learning Direction

Future activities may explore:

- Further investigation of filtering and sorting combinations
- Microsoft Graph advanced query limitations
- Alternative query construction methods
- Pagination for structured inventory reports
- Read-only application development
- User inventory report generation

Future learning will continue through practical, evidence-based Microsoft Graph exploration.

---


## December 24, 2026 – Microsoft Graph User Inventory Validation and Browser-Based Development Review (Phase 11)

### Overview

A practical Microsoft Graph Explorer session was conducted to validate a structured user inventory request and review a simplified browser-based approach to continued Microsoft Graph learning.

The session focused on retrieving selected user properties, reviewing JSON response structures, and evaluating documentation methods suitable for the current Developer Sandbox environment.

### Activities Completed

- Accessed Microsoft Graph Explorer
- Executed a read-only user inventory request
- Retrieved selected user properties
- Reviewed the returned JSON response
- Confirmed successful API execution
- Evaluated a basic user inventory reporting structure
- Reviewed JSON-to-CSV conversion concepts
- Assessed the suitability of browser-based development activities
- Established a simplified documentation approach
- Reviewed privacy considerations for public technical documentation

### Microsoft Graph Request Explored

GET https://graph.microsoft.com/v1.0/users?$select=displayName,userPrincipalName,accountEnabled

Observed Result:

- HTTP Status: 200 OK
- Response Time: 1,218 ms
- Records Returned: 3
- Selected Properties: 3
- Outcome: Successful

The response returned three user records containing the requested properties.

All three returned records had accountEnabled set to true.

These observations reflect the response received during the session and do not establish the complete user inventory of the environment.

### Key Learning Observations

#### Observation 1 – Structured User Inventory

Microsoft Graph Explorer successfully retrieved selected user properties using a read-only API request.

The response demonstrated how user information can be represented within a JSON collection.

#### Observation 2 – Browser-Based Exploration

Microsoft Graph Explorer remains suitable for practical API learning without requiring local scripting tools or system-level administration.

#### Observation 3 – Reporting Concepts

The session reviewed how selected JSON properties could be organized into a structured report.

No CSV report or export file was generated during this activity.

#### Observation 4 – Documentation Sustainability

The current learning approach prioritizes reproducible API requests, observed results, and technical explanations rather than storing exported datasets.

This supports continued documentation without introducing unnecessary dependencies on unavailable storage services.

#### Observation 5 – Data Privacy

Microsoft Graph responses may contain account identifiers, email addresses, organizational details, and other tenant-specific information.

Public documentation should preserve technical findings without exposing identifiable records or complete API responses.

### Data Privacy and Documentation

Microsoft Graph activities are documented through API requests, observed response behavior, and technical learning outcomes.

Raw API responses, exported datasets, authentication information, and identifiable tenant records are not published in this repository.

Instead, documentation focuses on reproducible request examples, generalized observations, troubleshooting findings, and verified learning outcomes.

This approach supports transparent technical documentation while protecting the confidentiality and integrity of the Developer Sandbox environment.

### Learning Outcome

The session successfully validated a structured Microsoft Graph user inventory request and established a simplified browser-based approach for continued learning.

The activity reinforced the value of reproducible API testing, response interpretation, and privacy-conscious documentation.

### Next Learning Direction

Future activities may explore:

- Additional read-only Microsoft Graph requests
- Query parameter combinations
- API response interpretation
- Supported Microsoft 365 resources
- Browser-based technical experimentation
- Practical Microsoft Graph troubleshooting

Future development activities will continue according to available platform capabilities and actual learning opportunities.

---


## December 29, 2026 – Sustainable Software Development Study

### Overview

A conceptual study session was conducted to explore sustainable software development principles and their importance in long-term technology learning and maintenance.

The session focused on understanding maintainability, reliability, adaptability, documentation, and responsible development practices.

No technical implementation, API testing, or platform configuration activities were performed.

### Study Topics

#### 1. Maintainability

Maintainability refers to the ability to understand, update, and improve software systems over time.

Clear documentation, organized structures, and manageable designs contribute to long-term maintainability.

#### 2. Reliability

Reliability focuses on the ability of software systems to operate consistently and predictably under defined conditions.

Reliable development practices include appropriate testing, monitoring, and careful evaluation of changes.

#### 3. Adaptability

Adaptability refers to the ability of systems and development practices to respond to changing requirements, technologies, and available resources.

Sustainable development approaches should accommodate change without requiring unnecessary complexity.

#### 4. Documentation and Knowledge Preservation

Documentation supports long-term knowledge retention by recording important concepts, technical findings, decisions, and lessons learned.

Well-maintained documentation improves understanding and supports future learning activities.

#### 5. Responsible Development

Responsible development emphasizes careful planning, appropriate testing, security awareness, and consideration of technical limitations.

Development activities should prioritize meaningful outcomes rather than unnecessary implementation.

### Key Learning Observations

- Sustainable development emphasizes long-term maintainability over short-term activity volume.
- Reliability requires consistent evaluation and appropriate testing.
- Adaptability supports continued learning when technical capabilities change.
- Documentation helps preserve knowledge beyond individual development sessions.
- Responsible development practices reduce unnecessary technical complexity.

### Learning Outcome

The study reinforced the importance of maintainability, reliability, adaptability, documentation, and responsible development.

These principles provide a foundation for evaluating future technical activities and maintaining sustainable learning practices.

### Next Learning Direction

Future study sessions may explore:

- Software development lifecycle fundamentals
- Requirements analysis
- Testing and validation concepts
- Software maintenance practices
- Technical documentation standards
- Responsible technology development

Future activities will continue according to actual learning opportunities and available capabilities.

---
