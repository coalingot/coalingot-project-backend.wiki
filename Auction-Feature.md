# see all auction list

[GET] : http://localhost:8080/see-all-auction

```
[
     {
	"auctionId": Integer,
	"auctionItem": [Item]
	"startDate": "TimeStamp",
	"endDate": "TimeStamp",
	"histories": [AuctionUser]
    }
]
```

example
```
[
         {
		"auctionId": 3,
		"auctionItem": {
			"itemId": 3,
			"itemName": "Item 3",
			"itemImage": "https://randomwordgenerator.com/img/picture-generator/54e8dd444253a514f1dc8460962e33791c3ad6e04e507440772872dc9344c6_640.jpg",
			"itemDescription": "It is an item number 3"
		},
		"startDate": "2022-02-07T15:54:29.520+00:00",
		"endDate": "2022-02-07T15:54:29.520+00:00",
		"histories": [
			{
				"auctionUser": {
					"username": "Coal123",
					"email": "Coal@ingot.com"
				},
				"submitPrice": 12.5,
				"submitAt": "2022-02-07T15:54:33.792+00:00"
			},
			{
				"auctionUser": {
					"username": "Coal123",
					"email": "Coal@ingot.com"
				},
				"submitPrice": 12.5,
				"submitAt": "2022-02-07T15:54:34.612+00:00"
			},
			{
				"auctionUser": {
					"username": "Coal123",
					"email": "Coal@ingot.com"
				},
				"submitPrice": 12.5,
				"submitAt": "2022-02-07T15:54:35.472+00:00"
			}
		]
```

# submit price

[POST] : http://localhost:8080/submit-price

body 
```
{
    "auctionId" : Integer,
    "userId" : Integer,
    "submitPrice" : Double
}
```

example 
```
{
    "auctionId" : 3,
    "userId" : 1,
    "submitPrice" : 12.50
}
```