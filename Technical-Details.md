# Data Model
    Trend:
        name      = String  # Trending Topic name
        woeid     = Integer # Region
        timestamp = Integer # Insert time
        time      = Integer # Time span (or duration)

# Data Statistics
Daily (max(50)*request_frequency(10min)=max(7200)) new entries are inserted for every different woied. Currently (February 28) there are 1.7M entries in the datastore. Total size of entities are 249MB (or 1.7GB with indexes.)

# Fetch Strategies
GetTrends with woeid, startTimestamp, endTimestamp=0
* Divide time range to 6 piece (between startTimestamp and endTimestamp) (dividing time range is used for parallel data-store calls)
* For every time range fetch trends asynchronously 
    Trend.query(Trend.timestamp >= start_time,
		Trend.timestamp < end_time,
		Trend.woeid == woeid)
         .order(-Trend.timestamp)
	 .fetch_async(limit=None)
* Append all results
* Sort and merge trends by summing time values of same named trends
* Cache result with its start and end time (Before every GetTrends request check for the cache)

# Sample (Client) Requests
* tt-history.appspot.com/rpc?woeid=23424969&history=ld&limit=50 (Most talked 50 trending topics of last day in TURKEY (woeid=23424969))
* tt-history.appspot.com/rpc?woeid=23424969&timestamp=1425074400&end_timestamp=1425160800&limit=50 (Most talked 50 trending topics in TURKEY (woeid=23424969) between 02/28/2015, 12:00:00 AM GMT+2:00 (1425074400) and 3/1/2015, 12:00:00 AM GMT+2:00 (1425160800))