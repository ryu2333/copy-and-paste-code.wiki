### Problem: On every month marketing email goes out. Distribution list of those email is not always same. Some contacts are added or removed to/from each email distribution list. Write a sql query that shows contacts who got added(or removed) to current email from prior email.

table: MarketingEmail

MarketingEmailId 	| EmailSent	| EmailName <br />
1	| 2023-09-01	| Sales & Discount  <br />
2	| 2023-09-02	| New Produc Email <br />
3	| 2023-10-02	| Sales & Discount  <br />
4	| 2023-10-02	| Discount Email <br />
5	| 2023-11-01	| Sales & Discount  <br />
6	| 2023-11-03	| Discount Email <br />

table: EmailRecipient

MarketingEmailId	| RecipientEmail <br />
1	|	a@test.com <br />
1	|	b@test.com <br />
3	|	a@test.com <br />
5	|	a@test.com <br />
5	|	c@test.com <br />
2	|	a@test.com <br />
4	|	a@test.com <br />
4	|	b@test.com <br />
4	|	c@test.com <br />
6	|	a@test.com <br />
6	|	b@test.com <br />
6	|	d@test.com <br />

***

### Solution: 
1. To compare distribution list of current email vs prior email, you need both prior and current MarketingEmailId on same row

`select lag(MarketingEmailId) over(partition by EmailName order by EmailSent) as PriorMarketingEmailId, MarketingEmailId, EmailSent, EmailName`<br />
`into #mktEmail ` <br />
`from MarketingEmail ` <br />


2. new recipients that were added to current email distribution list that were not in prior email 

`select me.EmailName, me.EmailSent, me.MarketingEmailId, er.Recipient, RecipientStatus = 'Added' `<br />
`from #mktEmail me` <br />
`left join EmailRecipient er on me.MarketingEmailId = er.MarketingEmailId ` <br />
`where er.Recipient not in (` <br />
`	select Recipient from EmailRecipient preEr where me.PrevMarketEmailId = preEr.MarketingEmailId` <br />
`) ` <br />
`and me.PrevHubMarketEmailId is not null` <br />

3. recipients that were removed from current email distribution list that were present in prior email

`select me.EmailName, me.EmailSent, me.MarketingEmailId, er.Recipient, RecipientStatus = 'Removed'` <br />
`from #mktEmail me` <br />
`left join EmailRecipient er on me.PrevMarketEmailId = er.MarketingEmailId ` <br />
`where er.Recipient not in (` <br />
`	select Recipient from EmailRecipient preEr where me.MarketingEmailId = preEr.MarketingEmailId` <br />
`)` <br />
`and me.PrevHubMarketEmailId is not null` <br />