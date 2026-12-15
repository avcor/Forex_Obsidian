> This page will describe about how news will affect the trading & what are the things will bot consider in market during that time. 
## [[RSI 2 Mountains]]

## Purpose 
Need to test strategy that it works or not, with respect to news. *Not designing technical  strategy only, it is combination of fundamental and technical. Solely rely on technical will throw us off guard .* 
## Objectives
- Fetch news & determine its impact on the pair.  
- Train on data set A for strategy, improve it 
- Test on data set B
- Train the bot and make an algorithm that will run. 
- Put it in demo account
## News Impact 
> This section discuss about the importance of news and how price is affected due to news. 
- News comes in different types and precedence, order is defined in [[Bot News Crawler]].
- Before taking any trade we need to determine if there any news coming that can affect the trade. 
### News Rubric 
- Collect news - continuous fetch .
- Need to design a system that can rank news. 
- Read the news with expectation and what is the real value.  (AI agent)
- Sentiment of people. 
- Grading system 
	- News impact on price volatility.  
	- Position type 
	  E.g. lets assume that strategy suggest long position but news grading system marks it for short.
	  We will also keep track of score of news & strategy which appears most, how many of time strategy is taken to get idea what environment it works on best. 
- Generally, I have seen that news creates long candle of price. So mostly it is guaranteed that news has came out. 
## Account 
- Account size 100$ 
- Leverage 1:500 or 1:1000
- Pair - XAUUSD (1st precedence), EURUSD (last precedence, pick it up when I say)
- Planning to take high risk at smaller time frame.
- 100$ is not total account, it is the amount I am ready to loose 100% of it. So it act as 10% of 1000$ account.
## Work 
- Gathered the news related to the pair.
- Design [[#News Rubrik]].
- Design algorithm [[#RSI 3 Mountains]]
- Need to take account of spread - generally gold has 5.5 pips. 
- Test on data set A, find mistakes then improve - backtest on set B.
- Test on different currency pair. 
- If strategy is real then deploy on demo account, otherwise drop it. 
- Observe the account. 
### Stop 
These are position we need to design
- If position to be closed at point or after candle complete 
- Below the broken level by 0.5 × ATR (Need to connect)
- Time stop - neither stop nor target hit (Need to decide)

## Building Block 
Options we can have 
- RSI (chose length)  
- SMA (chose length )
- Relative volume - volume before and after 
- Bull vs Bear volume
- Regime (sideways or trend)