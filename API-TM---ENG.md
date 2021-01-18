## Content ##
### All items in the market: ###
1. [NameDB](https://github.com/danrom11/API_TM/wiki/API-TM---ENG#namedb)<br/>
2. [DownloadDB](https://github.com/danrom11/API_TM/wiki/API-TM---ENG#downloaddbstring-directory-string-namedb)<br/>
### Public APIs without authorization: ###
1. [History](https://github.com/danrom11/API_TM/wiki/API-TM---ENG#history)<br/>
### Item information: ###
1. [ItemInfo](https://github.com/danrom11/API_TM/wiki/API-TM---ENG#iteminfostring-classid-string-instanceid-string-language-string-yoursecretkey)<br/>
2. [ItemHistory](https://github.com/danrom11/API_TM/wiki/API-TM---ENG#itemhistorystring-classid-string-instanceid-string-yoursecretkey)<br/>
3. [GetFloatHash](https://github.com/danrom11/API_TM/wiki/API-TM---ENG#getfloathashstring-classid-string-instanceid-string-yoursecretkey)<br/>
4. [SellOffers](https://github.com/danrom11/API_TM/wiki/API-TM---ENG#selloffersstring-classid-string-instanceid-string-yoursecretkey)<br/>
5. [BestSellOffer](https://github.com/danrom11/API_TM/wiki/API-TM---ENG#bestsellofferstring-classid-string-instanceid-string-yoursecretkey)<br/>
6. [BuyOffers](https://github.com/danrom11/API_TM/wiki/API-TM---ENG#buyoffersstring-classid-string-instanceid-string-yoursecretkey)<br/>
7. [BestBuyOffer](https://github.com/danrom11/API_TM/wiki/API-TM---ENG#bestbuyofferstring-classid-string-instanceid-string-yoursecretkey)<br/>
8. [GetBaseName](https://github.com/danrom11/API_TM/wiki/API-TM---ENG#getbasenamestring-markethashname-string-yoursecretkey)<br/>
9. [GetItemDescription](https://github.com/danrom11/API_TM/wiki/API-TM---ENG#getitemdescriptionstring-classid-string-instanceid-string-yoursecretkey)<br/>
### Selling items: ###
1. [SetPrice](https://github.com/danrom11/API_TM/wiki/API-TM---ENG#setpricestring-classid-string-instanceid-string-yoursecretkey)<br/>
2. [RemoveAll](https://github.com/danrom11/API_TM/wiki/API-TM---ENG#removeallstring-yoursecretkey)<br/>
3. [ItemRequest](https://github.com/danrom11/API_TM/wiki/API-TM---ENG#itemrequeststring-botid-string-yoursecretkey)<br/>
4. [ReportCreatedTrade](https://github.com/danrom11/API_TM/wiki/API-TM---ENG#reportcreatedtradestring-requestid-string-tradeofferid-string-yoursecretkey)<br/>
5. [ReportFailedTrade](https://github.com/danrom11/API_TM/wiki/API-TM---ENG#reportfailedtradestring-requestid-string-yoursecretkey)<br/>
6. [MarketTrades](https://github.com/danrom11/API_TM/wiki/API-TM---ENG#markettradesstring-yoursecretkey)<br/>
7. [MassSetPrice](https://github.com/danrom11/API_TM/wiki/API-TM---ENG#masssetpricestring-name-string-price-string-yoursecretkey)<br/>
### Buying items: ###
1. [Buy](https://github.com/danrom11/API_TM/wiki/API-TM---ENG#buystring-classid-string-instanceid-string-price-string-hash-string-partner-string-token-string-yoursecretkey)<br/>
### Orders: ###
1. [GetOrders](https://github.com/danrom11/API_TM/wiki/API-TM---ENG#getordersstring-page-string-ext-string-yoursecretkey)<br/>
2. [InsertOrder](https://github.com/danrom11/API_TM/wiki/API-TM---ENG#insertorderstring-classid-string-instanceid-string-price-string-hash-string-partner-string-token-string-yoursecretkey)<br/>
3. [UpdateOrder](https://github.com/danrom11/API_TM/wiki/API-TM---ENG#updateorderstring-classid-string-instanceid-string-price-string-partner-string-token-string-yoursecretkey)<br/>
4. [ProcessOrder](https://github.com/danrom11/API_TM/wiki/API-TM---ENG#processorderstring-classid-string-instanceid-string-price-string-partner-string-token-string-yoursecretkey)<br/>
5. [DeleteOrders](https://github.com/danrom11/API_TM/wiki/API-TM---ENG#deleteordersstring-yoursecretkey)<br/>
6. [StatusOrders](https://github.com/danrom11/API_TM/wiki/API-TM---ENG#statusordersstring-yoursecretkey)<br/>
7. [GetOrdersLog](https://github.com/danrom11/API_TM/wiki/API-TM---ENG#getorderslogstring-yoursecretkey)<br/>
### Notifications: ###
1. [GetNotifications](https://github.com/danrom11/API_TM/wiki/API-TM---ENG#getorderslogstring-yoursecretkey)<br/>
2. [UpdateNotification](цвц)<br/>
### Account Actions: ###
1. [Trades](цвц)<br/>
2. [GetMoney](цвц)<br/>
3. [PingPong](цвц)<br/>
4. [GoOffline](цвц)<br/>
5. [SetSteamAPIKey](цвц)<br/>
6. [SetToken](цвц)<br/>
7. [GetToken](цвц)<br/>
8. [GetWSAuth](цвц)<br/>
9. [UpdateInventory](цвц)<br/>
10. [InventoryItems](цвц)<br/>
11. [OperationHistory](цвц)<br/>
12. [GetDiscounts](цвц)<br/>
13. [GetCounters](цвц)<br/>
14. [GetMyProfileHash](цвц)<br/>
15. [GetProfileItems](цвц)<br/>
16. [GetMySellOffers](цвц)<br/>
17. [GetItemsToGive](цвц)<br/>
### Search for items: ###
1. [SearchItemByName](цвц)<br/>
### Instant purchases (purchase without waiting for the transfer of the item) ###
1. [QuickItems](цвц)<br/>
2. [QuickBuy](цвц)<br/>
### Additionally: ###
1. [GetStickers](цвц)<br/>
2. [Test](цвц)<br/>
3. [GetChatLog](цвц)<br/>
4. [CheckBotStatus](цвц)<br/>

***

## NameDB() 
Information about items on the main page of the site is based on the offers of sellers who are currently online on the site. It is stored in a special database and updated once a minute. Thus, it makes no sense to scan the main page or search for items more often than once a minute and creates an excessive load on our server.
A database of all items on sale is available for download in a single file.
### Usage example
```c#
using API_TM;
 
string name = API_CSGO.NameDB();
```

## DownloadDB(string `directory`, string `namedb`)
A database of items on sale at a fixed point in time.<br/>
"csv" format delimiter ";", utf-8 encoding. Not updated.<br/>
Downloaded by WebClient.<br/>
### Parametrs
string `directory` - Download directory<br/>
string `namedb` - The name of the database file, csv format.
### Usage example
```c#
using API_TM;
 
string dir = "db";
string nameBase = items_730_1610153311.csv;

API_CSGO.DownloadDB(@dir, nameBase);
```

## History()
A list of the last 50 purchases from the entire marketplace.
### Usage example
```c#
using API_TM;
 
string history = API_CSGO.History();
```

## ItemInfo(string `classid`, string `instanceid`, string `language`, string `yoursecretkey`)
Information and offers about the sale of a particular item.
### Parametrs
string `classid` - The classid of the item in Steam can be found in the link to the item.<br/>
string `instanceid` - InstanceID of the item in Steam, can be found in the link to the item. <br/>
string `language` - In what language to get a description of the subject, possible values of ru or en.<br/>
string `yoursecretkey` - Your API key on the market.
### Usage example
```c#
using API_TM;
string id = "384801319";
string key = "Bpm2zO14H8YESg6I956g5SS3tf3AJ9O";

string item = API_CSGO.ItemInfo(id, "0", "RU", key);
```

## ItemHistory(string `classid`, string `instanceid`, string `yoursecretkey`)
Information about prices and the last 500 purchases of a particular item.
### Parametrs
string `classid` - The classid of the item in Steam can be found in the link to the item.<br/>
string `instanceid` - InstanceID of the item in Steam, can be found in the link to the item. <br/>
string `yoursecretkey` - Your API key on the market.
### Usage example
```c#
using API_TM;

string id = "384801319";
string key = "Bpm2zO14H8YESg6I956g5SS3tf3AJ9O";

string itemHistory = API_CSGO.ItemInfo(id, "0", key);
```

## GetFloatHash(string `classid`, string `instanceid`, string `yoursecretkey`)
Get a hash of an item for a Float Value request (wear) from a special server.
### Parametrs
string `classid` - The classid of the item in Steam can be found in the link to the item.<br/>
string `instanceid` - InstanceID of the item in Steam, can be found in the link to the item. <br/>
string `yoursecretkey` - Your API key on the market.
### Usage example
```c#
using API_TM;

string id = "384801319";
string key = "Bpm2zO14H8YESg6I956g5SS3tf3AJ9O";

string floaths = API_CSGO.GetFloatHash(id, "0", key);
```

## SellOffers(string `classid`, string `instanceid`, string `yoursecretkey`)
Receive offers for the sale of a specific item.
### Parametrs
string `classid` - The classid of the item in Steam can be found in the link to the item.<br/>
string `instanceid` - InstanceID of the item in Steam, can be found in the link to the item. <br/>
string `yoursecretkey` - Your API key on the market.
### Usage example
```c#
using API_TM;

string id = "384801319";
string key = "Bpm2zO14H8YESg6I956g5SS3tf3AJ9O";

string sellOffers = API_CSGO.SellOffers(id, "0", key);
```

## BestSellOffer(string `classid`, string `instanceid`, string `yoursecretkey`)
Receive offers for the sale of a specific item.
### Parametrs
string `classid` - The classid of the item in Steam can be found in the link to the item.<br/>
string `instanceid` - InstanceID of the item in Steam, can be found in the link to the item. <br/>
string `yoursecretkey` - Your API key on the market.
### Usage example
```c#
using API_TM;

string id = "384801319";
string key = "Bpm2zO14H8YESg6I956g5SS3tf3AJ9O";

string bestSellOffers = API_CSGO.BestSellOffer(id, "0", key);
```

## BuyOffers(string `classid`, string `instanceid`, string `yoursecretkey`)
Get a list of offers (orders) for the sale of an item. An item billed for this price will be instantly sold.
### Parametrs
string `classid` - The classid of the item in Steam can be found in the link to the item.<br/>
string `instanceid` - InstanceID of the item in Steam, can be found in the link to the item. <br/>
string `yoursecretkey` - Your API key on the market.
### Usage example
```c#
using API_TM;

string id = "384801319";
string key = "Bpm2zO14H8YESg6I956g5SS3tf3AJ9O";

string buyOffers = API_CSGO.BuyOffers(id, "0", key);
```

## BestBuyOffer(string `classid`, string `instanceid`, string `yoursecretkey`)
Get the highest bid (orders) for the sale of the subject. An item billed for this price will be instantly sold.
### Parametrs
string `classid` - The classid of the item in Steam can be found in the link to the item.<br/>
string `instanceid` - InstanceID of the item in Steam, can be found in the link to the item. <br/>
string `yoursecretkey` - Your API key on the market.
### Usage example
```c# 
using API_TM;

string id = "384801319";
string key = "Bpm2zO14H8YESg6I956g5SS3tf3AJ9O";

string bestBuyOffers = API_CSGO.BestBuyOffer(id, "0", key);
```

## GetBaseName(string `markethashname`, string `yoursecretkey`)
Get the base name of an item. Base name is the name of the item without the wear, rarity, or StatTrack modifiers.
### Parametrs
string `markethashname` - Market_hash_name of the item on Steam.<br/>
string `yoursecretkey` - Your API key on the market.
### Usage example
```c# 
using API_TM;

string mHash = "Tour%20of%20Duty%20Ticket";
string key = "Bpm2zO14H8YESg6I956g5SS3tf3AJ9O";

string baseName= API_CSGO.GetBaseName(mHash, key);
```

## GetItemDescription(string `classid`, string `instanceid`, string `yoursecretkey`)
Get only the item description and hash for the Buy method.
### Parametrs
string `classid` - The classid of the item in Steam can be found in the link to the item.<br/>
string `instanceid` - InstanceID of the item in Steam, can be found in the link to the item. <br/>
string `yoursecretkey` - Your API key on the market.
### Usage example
```c# 
using API_TM;

string id = "384801319";
string key = "Bpm2zO14H8YESg6I956g5SS3tf3AJ9O";

string itemDescriprion = API_CSGO.GetItemDescription(id, "0", key);
```

## SetPrice(string `classid`, string `instanceid`, string `yoursecretkey`)
List a new item for sale. To get a list of items to display, use the GetInv method.
### Parametrs
string `classid` - The classid of the item in Steam can be found in the link to the item.<br/>
string `instanceid` - InstanceID of the item in Steam, can be found in the link to the item. <br/>
string `yoursecretkey` - Your API key on the market.
### Usage example
```c# 
using API_TM;

string id = "384801319";
string key = "Bpm2zO14H8YESg6I956g5SS3tf3AJ9O";

string price = API_CSGO.SetPrice(id, "0", key);
```

## RemoveAll(string `yoursecretkey`)
Removal of all items from sale at once.
### Parametrs
string `yoursecretkey` - Your API key on the market.
### Usage example
```c# 
using API_TM;

string key = "Bpm2zO14H8YESg6I956g5SS3tf3AJ9O";

string result = API_CSGO.RemoveAll(key);
```

## ItemRequest(string `botid`, string `yoursecretkey`)
With this method, you can request the transfer of an item that was purchased from you or purchased by you. You will be sent an offline tradeoffer on Steam, which must be accepted within 2 minutes. A maximum of 20 items can be involved in one operation.
### Parametrs
string `botid` - The bot identifier, which can be found using the Trades method, is the ui_bid field for items with the status (ui_status) = 4.<br/>
string `yoursecretkey` - Your API key on the market.
### Usage example
```c# 
using API_TM;

string key = "Bpm2zO14H8YESg6I956g5SS3tf3AJ9O";
string botID = "354589802";

string result = API_CSGO.ItemRequest(botID, key);
```

## ReportCreatedTrade(string `requestId`, string `tradeOfferId`, string `yoursecretkey`)
System notification about successful trade creation.
### Parametrs
string `requestId` - Offer ID received in ItemRequest.<br/>
string `tradeOfferId` - ID of the trade offer created on Steam.<br/>
string `yoursecretkey` - Your API key on the market.
### Usage example
```c# 
using API_TM;

string key = "Bpm2zO14H8YESg6I956g5SS3tf3AJ9O";
string reqId= "354589802";
string treadeOfId= "423123";

string result = API_CSGO.ReportCreatedTrade(reqId, treadeOfId, key);
```

## ReportFailedTrade(string `requestId`, string `yoursecretkey`)
Calling this method is necessary if creating a trade is impossible due to the lack of required items. In this case, the system will re-create the item list the next time ItemRequest is called.
### Parametrs
string `requestId` - Offer ID received in ItemRequest.<br/>
string `yoursecretkey` - Your API key on the market.
### Usage example
```c# 
using API_TM;

string key = "Bpm2zO14H8YESg6I956g5SS3tf3AJ9O";
string reqId= "354589802";

string result = API_CSGO.ReportFailedTrade(reqId, key);
```

## MarketTrades(string `yoursecretkey`)
Get a list of trade offers that have currently been sent by the Market to your account and are awaiting confirmation on Steam.
### Parametrs
string `yoursecretkey` - Your API key on the market.
```c# 
using API_TM;

string key = "Bpm2zO14H8YESg6I956g5SS3tf3AJ9O";

string result = API_CSGO.MarketTrades(key);
```

## MassSetPrice(string `name`, string `price`, string `yoursecretkey`)
Change the price at once for many items on sale by item name.
### Parametrs
string `name` - OR Item Name (This can be market_hash_name, market_name in English or Russian) OR the classid_instanceid of the item<br/>
string `price` - Price in kopecks (minimum 50).<br/>
string `yoursecretkey` - Your API key on the market.
### Usage example
```c# 
using API_TM;

string key = "Bpm2zO14H8YESg6I956g5SS3tf3AJ9O";
string name= "lol";
string price = "8000"

string result = API_CSGO.MassSetPrice(name, price, key);
```

## Buy(string `classid`, string `instanceid`, string `price`, string `hash`, string `partner`, string `token`, string `yoursecretkey`)
Purchase of an item. In our system, you can only buy one item per request.
### Parametrs
string `classid` - Ids of the item that can be found in the link to the item. https://market.dota2.net/item/57939770-57939888-Treasure+Key/ - key in Dota2. 57939770 - [classid], 57939888 - [instanceid].<br/>
string `instanceid` - Ids of the item that can be found in the link to the item. https://market.dota2.net/item/57939770-57939888-Treasure+Key/ - key in Dota2. 57939770 - [classid], 57939888 - [instanceid].<br/>
string `price` - The price in kopecks (an integer number) of a given lot, or you can specify any amount greater than the price of the cheapest lot, in the second case the item will be bought at the lowest price.<br/>
string `hash` - md5 from the item description. You can find it in the ItemInfo method answer. This was introduced so that you can be sure of buying exactly the thing you are buying. If this is not interesting for you, just send an empty string - that is, make a request like ... [price] //? Key = ...<br/>
string `partner` - Parameters of the trade link of the account that will receive the item. Only need to be specified if you want the item to be transferred directly not to you, but to another Steam user. This parameter works only in CS: GO and Dota2.<br/>
string `token` - Parameters of the trade link of the account that will receive the item. Only need to be specified if you want the item to be transferred directly not to you, but to another Steam user. This parameter works only in CS: GO and Dota2.<br/>
string `yoursecretkey` - Your API key on the market.
### Usage example
```c# 
using API_TM;

string key = "Bpm2zO14H8YESg6I956g5SS3tf3AJ9O";
string classid= "43212321";
string instanceid = "86549";
string hash = "d131dd02c5e6eec4693d9a0698aff95c";
string partner= "654756756754675463454353";
string token = "2392";
string price = "8000"

string result = API_CSGO.Buy(classid, instanceid, price, hash, partner, token, key);
```

## GetOrders(string `page`, string `ext`, string `yoursecretkey`)
Get a list of your orders, current at the moment. On the website: https://market.csgo.com/orders/
### Parametrs
string `page` - Page number, there are 500 items on the page. An optional parameter, if it is not specified in the response, you will receive only 2000 of your applications.<br/>
string `ext` - It can be 1 or 0, or it can be absent. If the value 1 is passed, then information about who the item will be transferred to is additionally displayed (see the InsertOrder method, the partner and token parameters).<br/>
string `yoursecretkey` - Your API key on the market.
### Usage example
```c# 
using API_TM;

string key = "Bpm2zO14H8YESg6I956g5SS3tf3AJ9O";
string page = "321";
string ext = "1"

string result = API_CSGO.GetOrders(page, ext, key);
```

## InsertOrder(string `classid`, string `instanceid`, string `price`, string `hash`, string `partner`, string `token`, string `yoursecretkey`)
Create a new request to automatically purchase an item.
### Parametrs
string `classid` - The ClassID of the item on Steam, can be found in the item link.<br/>
string `instanceid` - The InstanceID of the item on Steam, can be found in the item link.<br/>
string `price` - Price in kopecks, integer.<br/>
string `hash` - If you want to be sure that you are buying (see the Buy method), it is optional - you can send an empty string "[price] //? Key = ...<br/>
string `partner` - Steam user ID to whom the purchased item will be transferred.<br/>
string `token` - Token from the link for the exchange of the user to whom the item will be transferred.<br/>
string `yoursecretkey` - Your API key on the market.
### Usage example
```c# 
using API_TM;

string key = "Bpm2zO14H8YESg6I956g5SS3tf3AJ9O";
string classid= "43212321";
string instanceid = "86549";
string hash = "d131dd02c5e6eec4693d9a0698aff95c";
string partner= "654756756754675463454353";
string token = "2392";
string price = "8000"

string result = API_CSGO.InsertOrder(classid, instanceid, price, hash, partner, token, key);
```

## UpdateOrder(string `classid`, string `instanceid`, string `price`, string `partner`, string `token`, string `yoursecretkey`)
Modify / remove a request to automatically purchase an item.
### Parametrs
string `classid` - The ClassID of the item on Steam, can be found in the item link.<br/>
string `instanceid` - The InstanceID of the item on Steam, can be found in the item link.<br/>
string `price` - Price in kopecks, integer.<br/>
string `hash` - If you want to be sure that you are buying (see the Buy method), it is optional - you can send an empty string "[price] //? Key = ...<br/>
string `partner` - Steam user ID to whom the purchased item will be transferred.<br/>
string `token` - Token from the link for the exchange of the user to whom the item will be transferred.<br/>
string `yoursecretkey` - Your API key on the market.
### Usage example
```c# 
using API_TM;

string key = "Bpm2zO14H8YESg6I956g5SS3tf3AJ9O";
string classid= "43212321";
string instanceid = "86549";
string partner= "654756756754675463454353";
string token = "2392";
string price = "8000"

string result = API_CSGO.UpdateOrder(classid, instanceid, price, partner, token, key);
```

## ProcessOrder(string `classid`, string `instanceid`, string `price`, string `partner`, string `token`, string `yoursecretkey`)
Using this method, you can create, update, and delete an auto-purchase request for an item.<br/>
If the request is absent, it will be created, if present, it will be updated.When the price is updated to 0, the order will be deleted.
### Parametrs
string `classid` - The ClassID of the item on Steam, can be found in the item link.<br/>
string `instanceid` - The InstanceID of the item on Steam, can be found in the item link.<br/>
string `price` - Price in kopecks, integer.<br/>
string `hash` - If you want to be sure that you are buying (see the Buy method), it is optional - you can send an empty string "[price] //? Key = ...<br/>
string `partner` - Steam user ID to whom the purchased item will be transferred.<br/>
string `token` - Token from the link for the exchange of the user to whom the item will be transferred.<br/>
string `yoursecretkey` - Your API key on the market.
### Usage example
```c# 
using API_TM;

string key = "Bpm2zO14H8YESg6I956g5SS3tf3AJ9O";
string classid= "43212321";
string instanceid = "86549";
string partner= "654756756754675463454353";
string token = "2392";
string price = "8000"

string result = API_CSGO.ProcessOrder(classid, instanceid, price, partner, token, key);
```

## DeleteOrders(string `yoursecretkey`)
Delete all requests for automatic purchase of an item at once.
### Parametrs
string `yoursecretkey` - Your API key on the market.
### Usage example
```c# 
using API_TM;

string key = "Bpm2zO14H8YESg6I956g5SS3tf3AJ9O";

string result = API_CSGO.DeleteOrders(key);
```

## StatusOrders(string `yoursecretkey`)
Find out the status of orders.
### Parametrs
string `yoursecretkey` - Your API key on the market.
### Usage example
```c# 
using API_TM;

string key = "Bpm2zO14H8YESg6I956g5SS3tf3AJ9O";

string result = API_CSGO.StatusOrders(key);
```

## GetOrdersLog(string `yoursecretkey`)
This method helps to find out the history of triggering automatic buy orders. The last 100 orders are displayed.
### Parametrs
string `yoursecretkey` - Your API key on the market.
### Usage example
```c# 
using API_TM;

string key = "Bpm2zO14H8YESg6I956g5SS3tf3AJ9O";

string result = API_CSGO.GetOrdersLog(key);
```

## GetNotifications(string `yoursecretkey`)
Get a list of included price change notifications. On the website: https://market.csgo.com/mail/
### Parametrs
string `yoursecretkey` - Your API key on the market.
### Usage example
```c# 
using API_TM;

string key = "Bpm2zO14H8YESg6I956g5SS3tf3AJ9O";

string result = API_CSGO.GetNotifications(key);
```