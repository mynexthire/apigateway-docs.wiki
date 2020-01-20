## APIGateway
APIGateway allows clients to pull/push data in real-time from/to MyNextHire
- **Version**: 1.0
- **Host**: `api.mynexthire.com`
- **Protocols**: `https`
- **Accepts**: `application/json`
- **Responds With:** `application/json`

## Headers:
```
Content-Type:application/json
client-id:0
client-secret:**************************
```

## NOTES:

- Maximum of 16 days data can be requested in a single request
- Page size limit is of 300 items
- The API responses are in JSON format and there may be additional attributes returned in the response as and when the need arises. So make sure that integration can tolerate these additional JSON attributes; if returned in the response.
- All date-time formats are in UTC(24Hour Format). 
```
yyyy-MM-dd'T'HH:mm:ss.SSSZ 
2019-08-15T15:20:45.000+0000
```