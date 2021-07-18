[City of San Diego Electronic Filing System](https://efile.sandiego.gov/) @ https://efile.sandiego.gov/

The Search By Election page shows a list of Primary and General Elections with election dates. 
* https://efile.sandiego.gov/public/search/campaign/by-election

Refresh the page with the Chrome DevTools open to the Network tab and look for an item named **list**. Then check the Headers and Preview tabs. 

**Request URL:** https://efile.sandiego.gov/api/v1/public/campaign-search/election/list 
This returns a list of items. 

Each item contains the following fields
* election_date: string
* election_id: string
* election_type: string
* internal: boolean