[City of San Diego Electronic Filing System](https://efile.sandiego.gov/) @ https://efile.sandiego.gov/

### List of Elections

The Search By Election page shows an expandable list of Primary and General Elections with election dates. 
* https://efile.sandiego.gov/public/search/campaign/by-election

For example 
+ **11/03/2020**  General Election

Refresh the page with the Chrome DevTools open to the Network tab and look for an item named **list**. Then check the Headers tab for the Request URL and the Preview tab to view the returned data. 

**Request URL:** https://efile.sandiego.gov/api/v1/public/campaign-search/election/list 

The 'election/list' request returns a list of items containing the following fields
* election_date: string
* election_id: string
* election_type: string
* internal: boolean

Example:
* election_date: "11/03/2020"
* election_id: "c0cd8d33-f9d7-0ab4-1dab-d1a37216b7b3"
* election_type: "General"
* internal: false

### List of Offices for an election
If one of the elections is expanded with the DevTools open the name of the request will match the election_id and will be appended to the end of the following request URL https://efile.sandiego.gov/api/v1/public/campaign-search/candidate/list/<election_id>

Example for the 11/03/2020 General election:

**Request URL:** https://efile.sandiego.gov/api/v1/public/campaign-search/candidate/list/c0cd8d33-f9d7-0ab4-1dab-d1a37216b7b3

The 'candidate/list' request for the example above returns a list of items containing the following fields

* City Attorney San Diego: array
* City Council San Diego - Dist 1: array
* City Council San Diego - Dist 3: array
* City Council San Diego - Dist 5: array
* City Council San Diego - Dist 7: array
* City Council San Diego - Dist 9: array
* Mayor San Diego: array
* success: boolean

### List of Candidates for an Office in an election
The 'City Council San Diego - Dist 9' array contains the following fields:
* agency: "City of San Diego"
* candidate_name: "Kelvin Barrios"
* coe_id: "5a259372-ba59-4c89-b005-02950bd545a7"
* district: "9"
* election_id: "c0cd8d33-f9d7-0ab4-1dab-d1a37216b7b3"
* filer_id: "e0a65f4c-6b7d-0332-39c6-14cb3ec58699"
* first_name: "Kelvin"
* jurisdiction_code: "CIT"
* jurisdiction_id: "a57cdd5a-9f1a-4d7f-9b9c-d11ce178726f"
* jurisdiction_name: "San Diego"
* jurisdiction_type: "City"
* last_name: "Barrios"
* middle_name: null
* office: "City Council"
* office_code: "CCM"
* office_id: "42174fe9-614f-4530-88ac-d1cd7167f779"
* suffix: null
* title: null


