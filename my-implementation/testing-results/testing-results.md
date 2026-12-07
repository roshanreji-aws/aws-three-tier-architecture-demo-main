# Testing Results

## Project: AWS Three-Tier Architecture Demo

| Test | Expected Result | Actual Result |
|---|---|---|
| Frontend access through Application Load Balancer | Website should open in a browser | Passed |
| Website title and content | Should display "Roshan Reji Demo" | Passed |
| Message submission | User should be able to enter a message | Passed |
| Backend processing | Submitted message should be processed by the backend | Passed |
| Database storage | Submitted message should be saved in the database | Passed |
| Message retrieval | Saved message should be displayed on the website | Passed |

## Overall Result

The application was successfully accessed through the frontend Application Load Balancer. Messages were submitted, saved in the database, and displayed on the website.

**Note:** Tests were performed while the AWS infrastructure was running. The resources were terminated after the demonstration to avoid ongoing costs.
