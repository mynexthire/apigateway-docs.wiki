## URL:
_Create/Update Role Library: For creating role library send id as 0. Similarly for updating role library send MNH roleLibrary Id_
```
apigateway/role_library/create_update
```

## Request Payload:
### Create RoleLibrary[id:0]
```json
{
  "id": 0,
  "jobCode": "CloudDeveloper",
  "designation": "Lead Cloud Developer",
  "jlId": 7,
  "crStreamId": 1,
  "yrsOfExpMin": 4,
  "yrsOfExpMax": 9,
  "ctcCurrency": "INR_Annual",
  "ctcBandLowEnd": 1800000,
  "ctcBandHighEnd": 2200000,
  "eduList": [
    39
  ],
  "skillsList": {
    "160": 1,
    "161": 0,
    "185": 0
  },
  "competenciesList": {
    "7553": 0,
    "7555": 1
  },
  "jobDescription": "UmVzcG9uc2liaWxpdGllcwpUZWNobmljYWwgdGVhbSBsZWFkIGZvciBkZXNpZ24sIGRldmVsb3BtZW50IGFuZCBtYWludGVuYW5jZSBvZiB0b29scyBhbmQgcHJvY2Vzc2VzIGluIHN1cHBvcnQgb2YgQ291cGEgQ2xvdWQgUGxhdGZvcm0KRGVzaWduLCBkZXZlbG9wIGFuZCBpbXBsZW1lbnQgIGF1dG9tYXRlZCBzb2x1dGlvbnMgdG8gYnVzaW5lc3MgY2hhbGxlbmdlcyB1dGlsaXppbmcgd2ViIGFuZCBjbG91ZCB0ZWNobm9sb2dpZXMKUGVyZm9ybSBkZXNpZ24gYW5kIGFuYWx5c2lzIGZvciBkZWxpdmVyYWJsZXMuIExlYWQgbGFyZ2UgcHJvamVjdCBkZXNpZ24gc2Vzc2lvbnMgZm9yIHN5c3RlbSBsZXZlbCBhcmNoaXRlY3R1cmUgc29sdXRpb25zLgpGb2xsb3cgYW5kIGVucmljaCB0aGUgdGVhbeKAmXMgU0RMQywgbGV2ZXJhZ2luZyBjb21tb24gQWdpbGUgbWV0aG9kb2xvZ2llcyBhbmQgcHJhY3RpY2VzLgpEZXZlbG9waW5nIHRoZSBidWlsZGluZyBibG9ja3MgdG8gc2NhbGUgdGhlIENvdXBhIENsb3VkIGZvciBvdXIgZ3Jvd2luZyBjdXN0b21lciBiYXNlCkZhY2lsaXRhdGUgY29udGludW91cyBjb2RlIGRlcGxveW1lbnQvZGVsaXZlcnlTZXJ2ZSBhcyBhIHN1YmplY3QgbWF0dGVyIGV4cGVydCBmb3IgYSB3aWRlIHJhbmdlIG9mIGFyZWFzLCBhcHBsaWNhdGlvbnMsIGFuZCB0ZWNobm9sb2dpZXM7IG1lbnRvciBvdGhlciB0ZWFtIG1lbWJlcnMgaW4gZGVzaWduL2NvZGluZyBzdGFuZGFyZHNDcm9zcyB0ZWFtIGNvb3JkaW5hdGlvbiAKCgoKUmVxdWlyZW1lbnRzOgpCUyBpbiBDb21wdXRlciBTY2llbmNlIG9yIGVxdWl2YWxlbnQgCkV4cGVyaWVuY2UgaW4gYnVpbGRpbmcgY2xvdWQgYXV0b21hdGlvbiBzb2x1dGlvbnMKRXhwZXJpZW5jZSBpbiBkZXZlbG9waW5nIHF1aWNrIFByb29mIG9mIENvbmNlcHRzRXhwZXJ0aXNlIGluIGNvZGluZyBwbGF0Zm9ybXMvZnJhbWV3b3JrcyAoZS5nLiBKQVZBL1J1YnkgLCBPT0QsIE9PUCxhbmQgQ29yZSBDbG91ZCBBcmNoaXRlY3R1cmUpClNvbGlkIHVuZGVyc3RhbmRpbmcgb2YgZGV2ZWxvcG1lbnQgbWV0aG9kb2xvZ2llcyBhbmQgdG9vbHMuCkFkdmFuY2VkIHVuZGVyc3RhbmRpbmcgb2Ygc29mdHdhcmUgZGV2ZWxvcG1lbnQgYW5kIHJlc2VhcmNoIHRvb2xzCkF0dGVudGlvbiB0byBkZXRhaWwgYW5kIHJlc3VsdHMgb3JpZW50ZWQsIHdpdGggYSBzdHJvbmcgY3VzdG9tZXIgZm9jdXMKQWJpbGl0eSB0byB3b3JrIGFzIHBhcnQgb2YgYSB0ZWFtIGFuZCBpbmRlcGVuZGVudGx5CkFuYWx5dGljYWwgYW5kIHByb2JsZW0tc29sdmluZyBza2lsbHMKVGVjaG5pY2FsIGNvbW11bmljYXRpb24gc2tpbGxzClByb2JsZW0tc29sdmluZyBhbmQgdGVjaG5pY2FsIGNvbW11bmljYXRpb24gc2tpbGxzCkFiaWxpdHkgdG8gcHJpb3JpdGl6ZSB3b3JrbG9hZCB0byBtZWV0IHRpZ2h0IGRlYWRsaW5lcw=="
}
```

### Update RoleLibrary[id:36]
```json
{
  "id": 36,
  "jobCode": "DataAnalyst",
  "designation": "Data Analyst",
  "jlId": 7,
  "crStreamId": 1,
  "yrsOfExpMin": 4,
  "yrsOfExpMax": 9,
  "ctcCurrency": "USD_Annual",
  "ctcBandLowEnd": 100000,
  "ctcBandHighEnd": 115000,
  "eduList": [
    39
  ],
  "skillsList": {
    "160": 0,
    "161": 0,
    "185": 0
  },
  "competenciesList": {
    "7553": 0,
    "7555": 0
  },
  "jobDescription": "UmVzcG9uc2liaWxpdGllcwpUZWNobmljYWwgdGVhbSBsZWFkIGZvciBkZXNpZ24sIGRldmVsb3BtZW50IGFuZCBtYWludGVuYW5jZSBvZiB0b29scyBhbmQgcHJvY2Vzc2VzIGluIHN1cHBvcnQgb2YgQ291cGEgQ2xvdWQgUGxhdGZvcm0KRGVzaWduLCBkZXZlbG9wIGFuZCBpbXBsZW1lbnQgIGF1dG9tYXRlZCBzb2x1dGlvbnMgdG8gYnVzaW5lc3MgY2hhbGxlbmdlcyB1dGlsaXppbmcgd2ViIGFuZCBjbG91ZCB0ZWNobm9sb2dpZXMKUGVyZm9ybSBkZXNpZ24gYW5kIGFuYWx5c2lzIGZvciBkZWxpdmVyYWJsZXMuIExlYWQgbGFyZ2UgcHJvamVjdCBkZXNpZ24gc2Vzc2lvbnMgZm9yIHN5c3RlbSBsZXZlbCBhcmNoaXRlY3R1cmUgc29sdXRpb25zLgpGb2xsb3cgYW5kIGVucmljaCB0aGUgdGVhbeKAmXMgU0RMQywgbGV2ZXJhZ2luZyBjb21tb24gQWdpbGUgbWV0aG9kb2xvZ2llcyBhbmQgcHJhY3RpY2VzLgpEZXZlbG9waW5nIHRoZSBidWlsZGluZyBibG9ja3MgdG8gc2NhbGUgdGhlIENvdXBhIENsb3VkIGZvciBvdXIgZ3Jvd2luZyBjdXN0b21lciBiYXNlCkZhY2lsaXRhdGUgY29udGludW91cyBjb2RlIGRlcGxveW1lbnQvZGVsaXZlcnlTZXJ2ZSBhcyBhIHN1YmplY3QgbWF0dGVyIGV4cGVydCBmb3IgYSB3aWRlIHJhbmdlIG9mIGFyZWFzLCBhcHBsaWNhdGlvbnMsIGFuZCB0ZWNobm9sb2dpZXM7IG1lbnRvciBvdGhlciB0ZWFtIG1lbWJlcnMgaW4gZGVzaWduL2NvZGluZyBzdGFuZGFyZHNDcm9zcyB0ZWFtIGNvb3JkaW5hdGlvbiAKCgoKUmVxdWlyZW1lbnRzOgpCUyBpbiBDb21wdXRlciBTY2llbmNlIG9yIGVxdWl2YWxlbnQgCkV4cGVyaWVuY2UgaW4gYnVpbGRpbmcgY2xvdWQgYXV0b21hdGlvbiBzb2x1dGlvbnMKRXhwZXJpZW5jZSBpbiBkZXZlbG9waW5nIHF1aWNrIFByb29mIG9mIENvbmNlcHRzRXhwZXJ0aXNlIGluIGNvZGluZyBwbGF0Zm9ybXMvZnJhbWV3b3JrcyAoZS5nLiBKQVZBL1J1YnkgLCBPT0QsIE9PUCxhbmQgQ29yZSBDbG91ZCBBcmNoaXRlY3R1cmUpClNvbGlkIHVuZGVyc3RhbmRpbmcgb2YgZGV2ZWxvcG1lbnQgbWV0aG9kb2xvZ2llcyBhbmQgdG9vbHMuCkFkdmFuY2VkIHVuZGVyc3RhbmRpbmcgb2Ygc29mdHdhcmUgZGV2ZWxvcG1lbnQgYW5kIHJlc2VhcmNoIHRvb2xzCkF0dGVudGlvbiB0byBkZXRhaWwgYW5kIHJlc3VsdHMgb3JpZW50ZWQsIHdpdGggYSBzdHJvbmcgY3VzdG9tZXIgZm9jdXMKQWJpbGl0eSB0byB3b3JrIGFzIHBhcnQgb2YgYSB0ZWFtIGFuZCBpbmRlcGVuZGVudGx5CkFuYWx5dGljYWwgYW5kIHByb2JsZW0tc29sdmluZyBza2lsbHMKVGVjaG5pY2FsIGNvbW11bmljYXRpb24gc2tpbGxzClByb2JsZW0tc29sdmluZyBhbmQgdGVjaG5pY2FsIGNvbW11bmljYXRpb24gc2tpbGxzCkFiaWxpdHkgdG8gcHJpb3JpdGl6ZSB3b3JrbG9hZCB0byBtZWV0IHRpZ2h0IGRlYWRsaW5lcw=="
}
```

## Response[RoleLibraryId]:
```
37
```

## Mandatory Fields:
```
crStreamId
jlId
jobCode
ctcCurrency
```

## Other Details:
**eduList:** MyNextHire education ids <br>
**skillsList:** Key: MyNextHire skill id. Value: Mandatory(1)/Optional(0) <br>
**competenciesList:** Key: MyNextHire competency id. Value: Mandatory(1)/Optional(0) <br>
**jobDescription:** Base64 encoded content

