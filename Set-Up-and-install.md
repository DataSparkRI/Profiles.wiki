####GitHub Repos    
The new version of RI Community-Profiles is:

* ProvidencePlan/Profiles 

####Installation

1. Clone ProvidencePlan/Profiles repo.
 * ```git clone git@github.com:ProvidencePlan/Profiles.git```

2.  Create a virtual environment 
 * ```virtualenv ENV```
 * ```source ENV/bin/activate```

3. Install requirements
 * ```cd Profiles/communityprofiles/```
 * ```pip install -r requirements.txt```

5. Copy and rename “local_settings.example.py” to “local_settings.py”
 * ```cp local_settings.example.py local_settings.py```

6. To use the Census API get a an API key
 * See http://www.census.gov/developers/tos/key_request.html
 * Update key info in “local_settings.py”.
 * Ex. ```CENSUS_API_KEY = 'key'```

7. Install Redis to run the task manager and application cache
 * http://redis.io/topics/quickstart 
 * http://vvv.tobiassjosten.net/linux/installing-redis-on-ubuntu-with-apt/

8. Install and Setup PostgreSQL Database
 * https://help.ubuntu.com/lts/serverguide/postgresql.html
 * ```sudo -u postgres createuser -S -D -R -P -E communityprofiles```
 * ```sudo -u postgres createdb -O profiles communityprofiles -E utf-8```

9. Install PostGIS2.0 or later
 * http://trac.osgeo.org/postgis/wiki/UsersWikiPostGIS21Ubuntu1404pkg 

10. Run the script ```bootstrap_app.sh```. It takes a DB name as a param
 * Update "local_settings.py” with db name.
 * Run ```./bootstrap_app.sh <DBname>``` from command line.

11. Load geographies
 * You can find sample data in ```/census/tools/sample_data/```
 * Ex. ```./manage.py load_geographies census/tools/sample_data/pageo2010.sample.sf1 2010```
 * For help run ```./manage.py load_geographies --help```
 * Geographies are created based on what is defined in local_settings SUM_LEVS

12. Run the Profiles api binary from the bin dir
* configure the profiles api settings file to use your database and redis connection
*./profiles_api settings.example.json :8080