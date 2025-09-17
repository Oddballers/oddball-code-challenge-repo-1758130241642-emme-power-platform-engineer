# oddball-code-challenge-repo-1758130241642-emme-power-platform-engineer

# Coding Challenge

## Problem Description
Wyatt, as part of your application for the Power Platform Engineer position, we have prepared an intermediate level coding challenge that will test your skills in Power Platform development. You will be required to demonstrate your ability to work with Microsoft Power Automate and Power Apps.

## Requirements
- Create a Power Automate flow that processes data from a SharePoint list.
- Ensure that the flow sends notifications based on specific conditions within the data.
- Develop a simple Power App that allows users to interact with the SharePoint data and trigger the flow.
- The flow and app should be functional and handle errors gracefully.

## Technical Specifications  
- You should use Microsoft Power Automate and Power Apps.
- The SharePoint list will contain at least three fields: Title (Text), Status (Choice), and Due Date (Date).
- The solution should be created within 90 minutes.
- Code must be written in a way that follows best practices for maintainability and readability.

## Starter Files

### File 1: `FlowDefinition.json`
```json
{
  "name": "NotifyOnStatusChange",
  "definition": {
    "$schema": "https://schema.management.azure.com/schemas/2016-06-01/workflowdefinition.json#",
    "triggers": {
      "When_an_item_is_created_or_modified": {
        "type": "ApiConnection",
        "inputs": {
          "host": {
            "api": {
              "id": "/providers/Microsoft.PowerApps/apis/shared_sharepointonline"
            },
            "connection": {
              "referenceName": "shared_sharepointonline"
            }
          },
          "method": "get",
          "path": "/datasets/default/items",
          "authentication": {
            "type": "Raw"
          }
        }
      }
    },
    "actions": {
      "Send_an_email": {
        "type": "ApiConnection",
        "inputs": {
          "host": {
            "api": {
              "id": "/providers/Microsoft.PowerApps/apis/shared_sendgrid"
            },
            "connection": {
              "referenceName": "shared_sendgrid"
            }
          },
          "method": "post",
          "path": "/v3/mail/send",
          "headers": {
            "Content-Type": "application/json"
          },
          "body": {
            "personalizations": [
              {
                "to": [
                  {
                    "email": "user@example.com"
                  }
                ],
                "subject": "Item Status Changed"
              }
            ],
            "from": {
              "email": "noreply@example.com"
            },
            "content": [
              {
                "type": "text/plain",
                "value": "The status of the item has changed."
              }
            ]
          }
        }
      }
    }
  }
}
```

### File 2: `PowerAppSource.js`  
```javascript
import React, { useState, useEffect } from 'react';
import { fetchData, sendNotification } from './api';

const PowerApp = () => {
  const [items, setItems] = useState([]);

  useEffect(() => {
    fetchData().then(data => {
      setItems(data);
    });
  }, []);

  const handleStatusChange = (id, newStatus) => {
    // Intentional bug: Missing API call to update the status in SharePoint
    console.log(`Changing status of item ${id} to ${newStatus}`);
    sendNotification(id); // This should be triggered correctly
  };

  return (
    <div>
      <h1>Power App</h1>
      <ul>
        {items.map(item => (
          <li key={item.id}>
            {item.title} - {item.status}
            <button onClick={() => handleStatusChange(item.id, 'Completed')}>Complete</button>
          </li>
        ))}
      </ul>
    </div>
  );
};

export default PowerApp;
```

### File 3: `api.js` (if applicable)
```javascript
export const fetchData = async () => {
  // Intentional bug: API endpoint is hardcoded and might not work
  const response = await fetch('https://api.example.com/sharepoint/items');
  const data = await response.json();
  return data;
};

export const sendNotification = async (id) => {
  const response = await fetch(`https://api.example.com/notify/${id}`, {
    method: 'POST',
  });
  if (response.status !== 200) {
    console.error('Failed to send notification');
  }
};
```

## Sample Data 
```csv
Title,Status,Due Date
"Task 1","Pending","2023-10-15"
"Task 2","In Progress","2023-10-20"
"Task 3","Completed","2023-10-10"
```

## Evaluation Criteria
- Functionality: Does the flow work as intended, and does the Power App interact correctly?
- Code Quality: Is the code clean, maintainable, and follows best practices?
- Error Handling: Are errors handled appropriately in both the flow and the app?
- Time Management: Can you complete the task within the 90-minute limit?

## Submission Instructions
- Submit the completed files in `.json`, `.js`, and `.csv` formats.
- Ensure that your code is well-commented and includes instructions on how to run the Power App and flow.
- Compress the files into a single `.zip` file and send it to the provided email address.