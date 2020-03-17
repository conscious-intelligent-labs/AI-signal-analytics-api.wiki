# AI-signal-analytics API
This API service is responsible for interacting with the Database and ensuring the entire system can be commanded and managed from a single interface.

## Functional Requirements

### API
**User**
Get/Create/Edit/Remove User


**Symbol/Pair**
Get(by: All/User/Symbol)/Add/Edit/Remove SP
Parameters:
* userToken
* SP
* Timeframe (5,15,30,60,240)

**Harmonic Patterns**
Get(by: All/User/Symbol)/Add/Edit/Remove HP
* userToken
* HP

**Analytics Settings**
GET/Add/Edit/Remove analytics-settings

Setting