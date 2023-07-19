Welcome to the job-portal-ns wiki!

# User Registration API

The user registration API allows users to register as either a seeker or a provider. Below are the details of the API:

<details>
  <summary>Click to expand</summary>

## Endpoint

- **URL:** `POST http://localhost:3000/user-registration`

## Request Payload

When registering as a seeker, the following payload must be sent:

```json
{
    "firstName": "Sandwich",
    "lastName": "Lover",
    "email": "sandwich@mail.com",
    "password": "sandwich@123",
    "mobileNo": "+910000000000",
    "dob": "01-JAN-2000",
    "role": "seeker",
    "isExperienced": true
}
```

When registering as a provider, the following payload must be sent:

```json
{
    "firstName": "Pizza",
    "lastName": "Guy",
    "email": "pizza@mail.com",
    "password": "harp@123",
    "mobileNo": "+910000000000",
    "dob": "01-JAN-2000",
    "role": "provider",
    "organization": "My Company"
}
```

### Syntax

```javascript
{
    "firstName": string,
    "lastName": string,
    "email": string,
    "password": string,
    "mobileNo": string,
    "dob": string,                       // in DD-MON-YEAR format
    "role": 'seeker' | 'provider',
    "isExperienced"?: boolean
    "organization"?: string
}
```

</details>
