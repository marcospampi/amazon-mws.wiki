# Response header
As of commit #0835e7a responses are extended to include new Headers values:
```javascript
response.Headers = {
                'x-mws-quota-max': res.headers['x-mws-quota-max'] || 'unknown',
                'x-mws-quota-remaining': res.headers['x-mws-quota-remaining'] || 'unknown',
                'x-mws-quota-resetson': res.headers['x-mws-quota-resetson'] || 'unknown',
                'x-mws-timestamp': res.headers['x-mws-timestamp'],
                'content-type': content_type || 'unknown',
                'content-charset' : charset || 'unknown',  //binaries only
                'content-length': res.headers['content-length'] || 'unknown',
                'content-md5' : res.headers['content-md5'],  //binaries only
                'date': res.headers['date'] || 'unknown', 
            }
```
_there's still stuff to add and fix_

# Text and binaries responses handling
```typescript
async function GetFeedSubmissionResult(FeedSubmissionId: string) {
    try {
        const amcli = new amazonMws(accessKey, accessSecret);
        const response = await amcli.feeds.search({
            'Version': '2009-01-01',
            'Action': 'GetFeedSubmissionResult',
            'SellerId': SELLER_ID,
            'MWSAuthToken': MWS_AUTH_TOKEN,
            'FeedSubmissionId': FeedSubmissionId
        });
        /* check for binaries */
        if(response.Headers['content-type'].indexOf('application') > -1)
            StuffWithBinaries(response.data);
        else
            StuffWithObjects(response);
    }
    catch(e){
        throw e;
    }  
}
```
Whenever the object has a content-type that includes 'application/xyz', the library will throw that buffer in `response.data`, with `response.Header` you can get extended informations about the data, such as `content-type`,`content-charset` and `content-md5`.


You final user are free to handle the data. Next commit will include an option for raw response for all the responses.