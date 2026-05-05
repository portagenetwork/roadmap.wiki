# DMP Assistant API - Version 2

This version of the DMP Assistant API allows users to authorize third-party applications to access the user's resources in DMP Assistant. This API complies with the [RDA Common Standard Metadata schema v1.0](https://github.com/RDA-DMP-Common/RDA-DMP-Common-Standard/blob/master/examples/JSON/JSON-schema/1.0/maDMP-schema-1.0.json). This is a metadata standard for data management plans that was established by the [Research Data Alliance](https://www.rd-alliance.org/groups/dmp-common-standards-wg/activity/).

## Making Requests

All endpoints in this API are relative to the following base URL:

`https://dmp-pgd.ca`

For example:

`https://dmp-pgd.ca/api/v2/heartbeat`

### Authentication

Most endpoints require an OAuth 2.0 access token provided as a Bearer token in the Authorization header.

Example:
```bash
curl -H "Authorization: Bearer YOUR_ACCESS_TOKEN" "https://dmp-pgd.ca/api/v2/plans"
```
(Only the `/api/v2/heartbeat` endpoint does not require authentication.)

# Table of Contents

1. [Authentication](#authentication)
   - [Generating a user access token](#generating-a-user-access-token)
   - [Registering a client application in the system](#registering-a-client-application-in-the-system)
2. [Pagination](#pagination)
3. [Quick Start](#quick-start)
4. [Heartbeat](#heartbeat)
5. [Me](#me)
6. [Plans](#plans)
   - [List plans](#plans)
   - [Get a plan by ID](#get-apiv2plansid)
   - [Create a plan](#create-a-plan)
   - [Edit plan answers](#edit-plan-answers)
7. [Templates](#templates)
   - [List templates](#templates)
   - [Get a template by ID](#get-apiv2templatesid)

## Authentication

For simple integrations and testing, users can generate an access token directly from the DMP Assistant interface as described below.

Third-party applications that need to authenticate users programmatically should consult [OAuth 2.0 Authentication](https://github.com/portagenetwork/roadmap/wiki/OAuth-2.0-Authentication).

### Generating a user access token
Users can generate an access token directly from their DMP Assistant account.

1. Sign in to your **DMP Assistant** account.
2. Navigate to **Edit Profile** (`https://dmp-pgd.ca/users/edit`).
3. Select the **API Access** tab.
4. Click **Regenerate token** to generate a new access token.

After generating a token, it can be used to authenticate API requests by including it in the Authorization header using the Bearer token format:

`Authorization: Bearer YOUR_ACCESS_TOKEN`

Example request:

```bash
curl -H "Authorization: Bearer YOUR_ACCESS_TOKEN" "https://dmp-pgd.ca/api/v2/plans"
```

Note: Regenerating an access token will invalidate any previously issued token associated with the account.

### OAuth Authorization Code Grant

#### Registering a client application in the system
Typically, the representatives of a third-party application will approach and ask to register their application in the system. And with their application registered, a user who has an account in both systems will be able to pull their resources from DMP Assistant into the third-party application. 

To register a third-party application, a request must be made to the DMP Assistant service team to enable the application from their administrative functions.

## Quick Start

Use the examples below to quickly verify connectivity and authentication.

Check service availability:
```bash
curl "https://dmp-pgd.ca/api/v2/heartbeat"
```

Fetch your profile (requires a valid access token):
```bash
curl -H "Authorization: Bearer YOUR_ACCESS_TOKEN" "https://dmp-pgd.ca/api/v2/me"
```

List your accessible plans:
```bash
curl -H "Authorization: Bearer YOUR_ACCESS_TOKEN" "https://dmp-pgd.ca/api/v2/plans"
```

## Pagination
The API requests that return lists are paginated. The maximum number of items in a page is 100. Thus, the pagination parameters are the following:

| Name   | Description | Example |
| -------- | ------- | ------- |
| page  | Sets the page number   | page=3 |
| per_page | Sets the number of items per page  (maximum 100).    | per_page=100 |

## Endpoints
### Heartbeat
This endpoint does not require authentication because its sole purpose is to confirm to prospective clients that the API is up and running.

GET /api/v2/heartbeat 
| Method | Path | Description |
| -------- | ------- | ------- |
| GET  | /api/v2/heartbeat    | Returns confirmation that the API is up and running. |

### Parameters
None

### Responses
| Code | Description |
| -------- | ------- |
| 200  | OK  |

### Example request
```bash
curl "https://dmp-pgd.ca/api/v2/heartbeat"
```

### Example value
```JSON
{
  "application": "DMP Assistant",
  "source": "GET /api/v2/heartbeat",
  "time": "2020-02-13T19:47:04-07:00",
  "caller": "YOUR_OAUTH_APP",
  "code": 200,
  "message": "OK",
  "total_items": 0,
  "items": []
}
```

### Me

GET /api/v2/me
| Method | Path | Description |
| -------- | ------- | ------- |
| GET  | /api/v2/me    | Returns the profile info of the resource owner associated with  the access token. |

### Parameters
None

### Responses
| Code | Description |
| -------- | ------- |
| 200  | OK  |

### Example request
```bash
curl -H "Authorization: Bearer YOUR_ACCESS_TOKEN" "https://dmp-pgd.ca/api/v2/me"
```

### Example value
```JSON
{
  "firstname": "DMP",
  "surname": "Administrator",
  "email": "dittest@ualberta.ca",
  "organisation": "Digital Research Alliance of Canada",
  "language": "English (CA)"
}
```

### Plans
The `/api/v2/plans` endpoint currently supports only the Authorization Code Grant (ACG) flow and returns plans where the user has an active role.
 
We are working on a new feature where users must verify that they are a member of an organisation (using SSO) before switching to that organisation in DMP Assistant. Once this feature is in place, the `/api/v2/plans` endpoint can be updated to include plans shared with the user's organisation in DMP Assistant.

In addition, we will be developing support for the Client Credentials (CC) flow in the v2 API. That flow will be for organisational admins (whereas the ACG flow is for standard users), so org-admins will be able to retrieve their own plans (that is, plans where they have an active role) as well as their organisation's plans in DMP Assistant.


GET /api/v2/plans
| Method | Path | Description |
| -------- | ------- | ------- |
| GET  | /api/v2/plans    | Returns the plans that the resource owner has access to. |

### Parameters
A flag titled `complete` can be included as `?complete=true` to form the endpoint `/api/v2/plans?complete=true`. This returns all questions and answers for all plans. It defaults to false and is therefore compliant with the RDA metadata standard, but can be passed with a value of true to include plan questions and answers.

### Responses
| Code | Description |
| -------- | ------- |
| 200  | OK  |

### Example requests
Retrieve all resource owner plans:
```bash
curl -H "Authorization: Bearer YOUR_ACCESS_TOKEN" "https://dmp-pgd.ca/api/v2/plans"
```
Retrieve all resource owner plans, including all questions and answers:
```bash
curl -H "Authorization: Bearer YOUR_ACCESS_TOKEN" "https://dmp-pgd.ca/api/v2/plans?complete=true"
```


### Example value
```JSON
{
  "application": "DMP Assistant",
  "source": "GET /api/v2/plans",
  "time": "2020-06-11T15:32:04-07:00",
  "caller": "YOUR_OAUTH_APP",
  "code": 200,
  "message": "OK",
  "page": 1,
  "per_page": 20,
  "total_items": 248,
  "next": "/api/v2/plans?page=2&per_page=20",
  "items": [
    {
      "dmp": {
        "schema": "https://github.com/RDA-DMP-Common/RDA-DMP-Common-Standard/tree/master/examples/JSON/JSON-schema/1.0",
        "title": "USGS CDR/ECV DMP",
        "language": "eng",
        "created": "2013-01-07T19:06:11Z",
        "modified": "2020-04-27T22:38:23Z",
        "ethical_issues_exist": "unknown",
        "dmp_id": {
          "type": "url",
          "identifier": "http://localhost:3000/api/v2/plans/5119"
        },
        "contact": {
          "name": "Jane Doe",
          "mbox": "jane.doe@example.org",
          "affiliation": {
            "name": "Example University",
            "abbreviation": "EU",
            "affiliation_id": {
              "type": "ror",
              "identifier": "https://ror.org/124abc0000a"
            }
          }
        }
      }
    }
  ]
}
```

GET /api/v2/plans/:id
| Method | Path | Description |
| -------- | ------- | ------- |
| GET  | /api/v2/plans/:id    | Returns the plan with the specified id. |

### Parameters
This endpoint will also support the `?complete=true` flag, which will return all questions and answers to the plan with the specified id.

### Responses
| Code | Description |
| -------- | ------- |
| 200  | OK  |

### Example requests
Retrieve a plan:
```bash
curl -H "Authorization: Bearer YOUR_ACCESS_TOKEN" "https://dmp-pgd.ca/api/v2/plans/123"
```
Retrieve a plan, including all questions and answers:
```bash
curl -H "Authorization: Bearer YOUR_ACCESS_TOKEN" "https://dmp-pgd.ca/api/v2/plans/123?complete=true"
```

### Example value
```JSON
{
  "application": "DMP Assistant",
  "source": "GET /api/v2/plans/123",
  "time": "2020-02-07 14:04:01 UTC",
  "caller": "YOUR_OAUTH_APP",
  "code": 200,
  "message": "OK",
  "total_items": 1,
  "items": [
    {
      "dmp": {
        "schema": "https://github.com/RDA-DMP-Common/RDA-DMP-Common-Standard/tree/master/examples/JSON/JSON-schema/1.0",
        "title": "Examination of some interesting topics in biochemistry",
        "language": "eng",
        "created": "2019-08-19T15:45:07Z",
        "modified": "2020-04-24T22:28:22Z",
        "ethical_issues_exist": "unknown",
        "dmp_id": {
          "type": "url",
          "identifier": "http://localhost:3000/api/v2/plans/123"
        },
        "contact": {
          "name": "Jane Doe",
          "mbox": "jane.doe@example.edu",
          "affiliation": {
            "name": "Example University",
            "abbreviation": "EU",
            "affiliation_id": {
              "type": "ror",
              "identifier": "https://ror.org/124abc0000a"
            }
          },
          "contact_id": {
            "type": "orcid",
            "identifier": "0000-0000-0000-0000"
          }
        },
        "contributor": [
          {
            "name": "John Smith",
            "mbox": "john.smith@un.edu",
            "role": [
              "https://dictionary.casrai.org/Contributor_Roles/Data_curation",
              "https://dictionary.casrai.org/Contributor_Roles/Investigation"
            ],
            "affiliation": {
              "name": "University of Nowhere",
              "abbreviation": "UofN",
              "affiliation_id": {
                "type": "ror",
                "identifier": "https://ror.org/123abc45y"
              }
            },
            "contributor_id": {
              "type": "orcid",
              "identifier": "https://orcid.org/0000-0000-0000-0000"
            }
          }
        ],
        "project": [
          {
            "title": "Examination of some interesting topics in biochemistry"
          }
        ],
        "dataset": [
          {
            "title": "DMP Dataset",
            "personal_data": "unknown",
            "sensitive_data": "unknown",
            "dataset_id": {
              "type": "url",
              "identifier": "http://localhost:3000/api/v2/plans/123"
            },
            "distribution": [
              {
                "title": "PDF - Testing our maDMP JSON export",
                "data_access": "open",
                "download_url": "http://localhost:3000/plans/123/export.pdf",
                "format": [
                  "application/pdf"
                ]
              }
            ]
          }
        ],
        "extension": [
          {
            "dmproadmap": {
              "template": {
                "id": 437,
                "title": "EF - Biochemistry"
              }
            }
          }
        ]
      }
    }
  ]
}
```

### Create a Plan
Creates a new plan

### POST /api/v2/plans


### Authentication

Uses the standard authentication method described in [OAuth 2.0 Authentication](https://github.com/portagenetwork/roadmap/wiki/OAuth-2.0-Authentication).

The access token must include:
```
scope=write
```
The plan is created on behalf of the user associated with the access token.

### Request:
```curl
curl -v -X POST https://dmp-pgd.ca/api/v2/plans \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

### Request Body

Follows the [RDA DMP Common Standard v1.x JSON schema](https://github.com/RDA-DMP-Common/RDA-DMP-Common-Standard).

### Notes

- The `contact` section is not used and should be omitted.
- The authenticated user is used as the DMP contact.
- If no template is specified, the default template will be used:
  https://dmp-pgd.ca/template_export/878086536.pdf

### Optional fields

- `dmproadmap_template_id`
- `dmproadmap_funding_opportunity_id`
- `dmproadmap_host_id`
- `affiliation` (within `contributor`)

### Field requirements

- `dmp_id` is optional. If provided, it will be returned as `dmproadmap_external_system_id`.

- `contributor.role` must use values from:
  https://credit.niso.org/contributor-roles

- `affiliation.affiliation_id` and `funding.funder_id` must come from:
  https://ror.org  
  https://www.crossref.org/services/funder-registry/

- `distribution.host.dmproadmap_host_id` must come from:
  https://www.re3data.org

- `license.license_ref` must come from:
  https://spdx.org/licenses/

- Only one license per dataset distribution is supported.

This endpoint expects you to pass in a RDA Common Standard representation of a DMP as JSON:
### Example

```json
{
  "dmp": {
    "title": "Example DMP",
    "description": "Example description",
    "language": "eng",
    "ethical_issues_exist": "unknown",
    "dmp_id": {
      "type": "other",
      "identifier": "internal-id-123"
    },
    "contributor": [
      {
        "name": "Samantha Smith",
        "mbox": "samantha.smith@example.org",
        "role": [
          "http://credit.niso.org/contributor-roles/investigation"
        ]
      }
    ],
    "dataset": [
      {
        "type": "dataset",
        "title": "Sample Dataset",
        "personal_data": "no",
        "sensitive_data": "no",
        "distribution": [
          {
            "title": "Dataset Distribution",
            "data_access": "embargoed",
            "host": {
              "title": "Example Repository",
              "dmproadmap_host_id": {
                "type": "url",
                "identifier": "https://www.re3data.org/api/v1/repository/r3d100011533"
              }
            },
            "license": [
              {
                "license_ref": "http://spdx.org/licenses/EUPL-1.0.json"
              }
            ]
          }
        ]
      }
    ],
    "dmproadmap_template": {
      "id": 999
    }
  }
}
```


### Response
If a new DMP was successfully created an HTTP 201 Created is returned:
```JSON
{ 
  "application": "DMP Assistant",
  "source": "POST /api/v2/plans/",
  "time": "2020-02-07T14:04:01-07:00",
  "caller": "YOUR_OAUTH_APP",
  "code": 201, 
  "message": "Created", 
  "items": [{
    "dmp": "<< See an example of the full DMP JSON below in the 'Retrieve a Plan' section >>"
  }],
  "errors": []
}
```
If the request’s JSON was not properly formatted or does not contain the minimum amount of information to create a new DMP then an HTTP 400 Bad Request will be returned along with the following JSON body:
```JSON
{ 
  "application": "DMP Assistant",
  "source": "POST /api/v2/plans/",
  "time": "2020-02-07T14:04:01-07:00",
  "caller": "YOUR_OAUTH_APP",
  "code": 400,
  "message": "BAD REQUEST", 
  "total_items": 0, 
  "items": [],
  "errors": ["dmp title cannot be blank", "invalid JSON format", "etc."],
}
```

### Edit Plan Answers

PUT /api/v2/plans/:id
| Method | Path | Description |
| -------- | ------- | ------- |
| PUT  | /api/v2/plans/:id    | Edits the plan's answers |

### Parameters
This endpoint will need to include an `answers` list that includes the `question_id` of the question being edited and the `value` of the answer. The answer in `value` will override whatever existing answer there is, and it will be the answer of the question if it is unanswered.

### Responses
| Code | Description |
| -------- | ------- |
| 200  | OK  |

### Example requests
Edit a plan
```bash
curl -X PUT "https://dmp-pgd.ca/api/v2/plans/123" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "answers": [
    { "question_id": 101, "value": "We will store data securely." }
  ]
}'
```

### Example value
```JSON
{
  "answers": [
    { "question_id": 101, "value": "We will store data securely." },
    { "question_id": 102, "value": "Data will be anonymized." }
  ]
}
```

### Templates
GET /api/v2/templates
| Method | Path | Description |
| -------- | ------- | ------- |
| GET  | /api/v2/templates    | Returns a list of all templates accessible by the resource owner sorted by organisation. |

### Parameters
None

### Responses
| Code | Description |
| -------- | ------- |
| 200  | OK  |

### Example request
```bash
curl -H "Authorization: Bearer YOUR_ACCESS_TOKEN" "https://dmp-pgd.ca/api/v2/templates"
```

### Example value
```JSON
{
  "application": "DMP Assistant",
  "source": "GET /api/v2/templates",
  "time": "2020-05-13T22:23:29-07:00",
  "caller": "YOUR_OAUTH_APP",
  "code": 200,
  "message": "OK",
  "page": 1,
  "per_page": 20,
  "total_items": 38,
  "next": "/api/v2/templates?page=2&per_page=20",
  "items": [
    {
      "dmp_template": {
        "title": "EF - Biochemistry",
        "description": "A biochemistry template for the Example Funder",
        "version": 3,
        "created": "2018-02-13T07:18:08Z",
        "modified": "2018-04-18T18:18:36Z",
        "affiliation": {
          "name": "Example Funder",
          "abbreviation": "EF",
          "affiliation_id": {
            "type": "ror",
            "identifier": "https://ror.org/000aaa0000"
          }
        },
        "template_id": {
          "type": "other",
          "identifier": "437"
        },
        "questions": [
          {
            "question_id": 68954,
            "text": "Which RDC datasets will be used in the research?"
          }
           ]
      }
    }
  ]
}
```

GET /api/v2/templates/:id
| Method | Path | Description |
| -------- | ------- | ------- |
| GET  | /api/v2/templates/:id    | Returns the template with the specified id. |

### Parameters
None


### Responses
| Code | Description |
| -------- | ------- |
| 200  | OK |
| 404  | Not Found |

### Example request
```bash
curl -H "Authorization: Bearer YOUR_ACCESS_TOKEN" "https://dmp-pgd.ca/api/v2/templates/437"
```

### Example value (200)
```JSON
{
  "application": "DMP Assistant",
  "source": "GET /api/v2/templates/437",
  "time": "2020-05-13T22:23:29-07:00",
  "caller": "YOUR_OAUTH_APP",
  "code": 200,
  "message": "OK",
  "total_items": 1,
  "items": [
    {
      "dmp_template": {
        "title": "EF - Biochemistry",
        "description": "A biochemistry template for the Example Funder",
        "version": 3,
        "created": "2018-02-13T07:18:08Z",
        "modified": "2018-04-18T18:18:36Z",
        "affiliation": {
          "name": "Example Funder",
          "abbreviation": "EF",
          "affiliation_id": {
            "type": "ror",
            "identifier": "https://ror.org/000aaa0000"
          }
        },
        "template_id": {
          "type": "other",
          "identifier": "437"
        },
        "questions": [
          {
            "question_id": 68954,
            "text": "Which RDC datasets will be used in the research?"
          }
        ]
      }
    }
  ]
}
```

### Example value (404)
```JSON
{
  "application": "DMP Assistant",
  "source": "GET /api/v2/templates/999999",
  "time": "2025-05-13T22:23:29-07:00",
  "caller": "YOUR_OAUTH_APP",
  "code": 404,
  "message": "NOT FOUND",
  "total_items": 0,
  "items": [],
  "errors": ["Template not found"]
}
```
