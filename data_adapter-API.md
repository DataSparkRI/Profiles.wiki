# data_adapter.py

## data(self, formula, geo_record, **kwargs):
This function will break your formula to parts. If formula = "P0120018+P0120019", then parser to [P0120018, P0120019].
LOOP [part1, part2....partn] to get_api_data(self, part, geo_record)
return val

## get_api_data(self, table, geo_record):
This function will build the API calls such as url, api_key, params
Example such as url = http://api.census.gov/data/2010/sf1?
params = {'key':your API key,
          'get':table,
          'for':'county+subdivision:003', 
          'in':'state:02+county:29'}
call get(self, url, params={})
return val

## get(self, url, params={}):
make this call
http://api.census.gov/data/2010/sf1?get=P0010001&for=county+subdivision:003&in=state:02+county:29
return val