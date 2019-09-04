To preserve the integrity and reliability of the platform, our APIs have the following rate limits.

The rate limit for common APIs is 15 requests/minute/api unless otherwise noted below.

## Common APIs

| Endpoint | Rate Limit | Additional Limits |
|----------|------------|-------------------|
| /*       | 15 requests/minute/api| 1. Maximum of 300 items per request will be returned. 2. Maximum of 16 days data can be requested in a single request|
|/resume/pdf_format/{cvId}|20 requests/minute/api|    |
|/master_data/*|2 requests/minute/api|    |
