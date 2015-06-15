### 1. Bill records
**API**: /invoice <br/>
**URL** `http://IP_Addr:PORT/{context_name}/invoice` <br/>
**Type**: Get <br/>
**Headers**:  None (OAuth will be integrated in future release)<br/>
**Parameters** : <br/>
userid: String<br/>
from : Date (Ex: 2015-01-12 01:10:00)<br/>
to : Date (Ex: 2015-01-13 09:30:00)<br/>
<br/>
**Response Code** : 200<br/>
**Request** : None<br/>

**Example Response**
 ```json
{
  "time": {
    "to": "2015-06-15 23:59",
    "from": "2015-06-15 00:00"
  },
  "charge": {
    "columns": [
      "time",
      "sequence_number",
      "userid",
      "usage",
      "price",
      "resource"
    ],
    "points": [
      [
        1434361731726,
        413986240001,
        "f83aa92bc3c64a3497b334cc712b0491",
        168549920000000,
        176134666399999.84,
        "cpu"
      ],
      [
        1434361731726,
        413986230001,
        "f83aa92bc3c64a3497b334cc712b0491",
        168549920000000,
        176134666399999.84,
        "cpu"
      ]
    ]
  }
}
```
***