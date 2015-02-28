# Data Model
    Trend:
        name      = String  # Trending Topic name
        woeid     = Integer # Region
        timestamp = Integer # Insert time
        time      = Integer # Time interval (or duration)

# App Engine's Datastore

# Data Statistics
Daily 1440 new entries are inserted for every different woied.  Currently (February 28) there are 1.7M entries in the datastore. Total size of entities are 249MB (or 1.7GB with indexes.)

# Fetch Strategies