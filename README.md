# AWS Project - Build a Full End-to-End Web Application with 7 Services
**Tech Stack & AWS Services**

* Frontend: HTML5, CSS3, JavaScript, ArcGIS JS Map API
* Hosting & CI/CD: AWS Amplify (automated builds connected to GitHub)
* Authentication: Amazon Cognito User Pools (email verification & JWT tokens)
* API Layer: Amazon API Gateway (REST API with CORS & Cognito Authorizer)
* Compute: AWS Lambda (Node.js 26.x, ES Modules, @aws-sdk/client-dynamodb, @aws-sdk/lib-dynamodb)
* Database: Amazon DynamoDB (NoSQL key-value store with RideId partition key)
* Security: AWS IAM (least-privilege execution role for Lambda logging and DynamoDB PutItem)

**How It Works**

1. Static Web Hosting: AWS Amplify hosts the static frontend assets and automatically redeploys whenever changes are pushed to GitHub.
2. User Authentication: Users register, verify their email, and sign in via Amazon Cognito, receiving a JSON Web Token (JWT).
3. Authorized API Request: When a user selects a pickup point on the map and clicks Request Unicorn, the frontend sends a POST /ride request with the Cognito JWT in the Authorization header.
4. Serverless Backend Processing: Amazon API Gateway validates the JWT through a Cognito Authorizer and forwards the payload to AWS Lambda (RequestUnicorn2026) via Lambda Proxy Integration.
5. Data Persistence: The Lambda function selects an available unicorn from the fleet, writes the ride details (RideId, User, Unicorn, RequestTime) to the Rides2026 DynamoDB table, and returns a 201 Created response to animate the unicorn on the map.



## TL;DR
We're creating a web application for a unicorn ride-sharing service called Wild Rydes (from the original [Amazon workshop](https://aws.amazon.com/serverless-workshops)).  The app uses IAM, Amplify, Cognito, Lambda, API Gateway and DynamoDB, with code stored in GitHub and incorporated into a CI/CD pipeline with Amplify.

The app will let you create an account and log in, then request a ride by clicking on a map (powered by ArcGIS).  The code can also be extended to build out more functionality.

## Cost
All services used are eligible for the [AWS Free Tier](https://aws.amazon.com/free/).  Outside of the Free Tier, there may be small charges associated with building the app (less than $1 USD), but charges will continue to incur if you leave the app running.  Please see the end of the YouTube video for instructions on how to delete all resources used in the video.

## The Application Code
The application code is here in this repository.

## The Lambda Function Code
Here is the code for the Lambda function, originally taken from the [AWS workshop](https://aws.amazon.com/getting-started/hands-on/build-serverless-web-app-lambda-apigateway-s3-dynamodb-cognito/module-3/ ), and updated for Node 26.x:

```node
import { DynamoDBClient } from "@aws-sdk/client-dynamodb";
import { DynamoDBDocumentClient, PutCommand } from "@aws-sdk/lib-dynamodb";
import { randomBytes } from "crypto";

const client = new DynamoDBClient({});
const ddb = DynamoDBDocumentClient.from(client);

const fleet = [
    { Name: 'Bucephalus', Color: 'Golden', Gender: 'Male' },
    { Name: 'Shadowfax', Color: 'White', Gender: 'Male' },
    { Name: 'Rocinante', Color: 'Yellow', Gender: 'Female' },
];

export const handler = async (event) => {
    if (!event.requestContext?.authorizer) {
        return errorResponse('Authorization not configured', event.requestContext?.requestId);
    }

    const rideId = toUrlString(randomBytes(16));
    console.log('Received event (', rideId, '): ', event);

    const username = event.requestContext.authorizer.claims['cognito:username'];
    const requestBody = JSON.parse(event.body);
    const pickupLocation = requestBody.PickupLocation;

    const unicorn = findUnicorn(pickupLocation);

    try {
        await recordRide(rideId, username, unicorn);
        return {
            statusCode: 201,
            body: JSON.stringify({
                RideId: rideId,
                Unicorn: unicorn,
                Eta: '30 seconds',
                Rider: username,
            }),
            headers: {
                'Access-Control-Allow-Origin': '*',
            },
        };
    } catch (err) {
        console.error(err);
        return errorResponse(err.message, event.requestContext.requestId);
    }
};

function findUnicorn(pickupLocation) {
    console.log('Finding unicorn for ', pickupLocation.Latitude, ', ', pickupLocation.Longitude);
    return fleet[Math.floor(Math.random() * fleet.length)];
}

async function recordRide(rideId, username, unicorn) {
    await ddb.send(new PutCommand({
        TableName: 'Rides2026',
        Item: {
            RideId: rideId,
            User: username,
            Unicorn: unicorn,
            RequestTime: new Date().toISOString(),
        },
    }));
}

function toUrlString(buffer) {
    return buffer.toString('base64')
        .replace(/\+/g, '-')
        .replace(/\//g, '_')
        .replace(/=/g, '');
}

function errorResponse(errorMessage, awsRequestId) {
    return {
        statusCode: 500,
        body: JSON.stringify({
            Error: errorMessage,
            Reference: awsRequestId,
        }),
        headers: {
            'Access-Control-Allow-Origin': '*',
        },
    };
}
```

## The Lambda Function Test Function
Here is the code used to test the Lambda function:

```json
{
  "path": "/ride",
  "httpMethod": "POST",
  "headers": {
    "Accept": "*/*",
    "Authorization": "eyJraWQiOiJLTzRVMWZs",
    "content-type": "application/json; charset=UTF-8"
  },
  "queryStringParameters": null,
  "pathParameters": null,
  "requestContext": {
    "authorizer": {
      "claims": {
        "cognito:username": "the_username"
      }
    }
  },
  "body": "{\"PickupLocation\":{\"Latitude\":47.6174755835663,\"Longitude\":-122.28837066650185}}"
}
```

Screenshots
<img width="1912" height="802" alt="Screenshot 2026-12-15 232306" src="https://github.com/user-attachments/assets/b6460c30-f8ba-4c49-a999-ec6a2fc5fadf" />
<img width="1740" height="996" alt="Screenshot 2026-12-15 232118" src="https://github.com/user-attachments/assets/ba095051-c08b-438e-aa41-361064401c88" />
<img width="1915" height="766" alt="Screenshot 2026-12-15 232051" src="https://github.com/user-attachments/assets/4fbe5600-42ec-417b-8437-e2cbcd9e525d" />
<img width="1885" height="886" alt="Screenshot 2026-12-15 233746" src="https://github.com/user-attachments/assets/6cd1f85d-6490-4e91-b0c8-4ce1eab16700" />
