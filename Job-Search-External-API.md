### Overview
The searchJobs function retrieves job listings based on a search query, city, and country using the RapidAPI Job Search API.i use this exrernal api beacuse any on in CommuniCraft and has any skilles can find job 

### searchJobs Function
## Description
The searchJobs function searches for job listings based on user-provided parameters, including the search query, city, and country.

## Usage
This function is accessed via a GET request to the /jobs/search endpoint.

## Parameters
* work (query parameter): The search query for job listings (mandatory).
* city (query parameter): The city for job search (optional).
* country (query parameter): The country code for job search (optional, default is 'us' if not provided).
## Request
GET /jobs/search
## Request Parameters
* work: The search query for job listings.
* city: The city for job search.
* country: The country code for job search (default is 'us' if not provided).
## Responses
* Success Response: 
 Status: 200 OK
Content: An array of job listings matching the search criteria.
* Error Response: 
Status: 500 Internal Server Error
Content: An error message indicating a failure to retrieve job listings.
## Behavior
The searchJobs function makes an HTTP GET request to the RapidAPI Job Search API with the provided parameters (work, city, country). It retrieves job listings based on the search query and returns the results to the calling function.
## TEST:
# ![image](https://github.com/AsmaaSaleh1/CommuniCraft/assets/89479169/6188fb98-7841-47ca-a020-9424a5355e7c)
