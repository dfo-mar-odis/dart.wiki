BioChem is a Canadian national database to track biological and chemical ocean conditions. The first purpose of Dart is to allow scientists to compile data to produce At-Sea reports. The second purpose of Dart is to load that data to the national BioChem database. To upload data to BioChem Dart comes with a copy of the lookup tables used by BioChem for classifying and preforming quality control on data. To do this Dart uses fixture files (a Django feature) to load default data into Dart lookup tables that mirror BioChem lookup tables.

# Create a fixture file (dumpdata)
To create a fixture use the Django command `python -Xutf8 manage dumpdata --indent 4 [your model] -o [file name].json`, this will dump data in the exiting database to a JSON (JavaScript Object Notation) file that can then be loaded into other database with a model matching the 'your model' part of the command. 
********************************
**Note:**
When dumping data using this method the `-Xutf8` flag is **very** important to avoid issues with character encodings
********************************
# Load data from a fixture (loaddata)
To load data from a fixture file use the Django command `python manage loaddata [file name]`, if the JSON file is in a Django fixture directory the fixture will be loaded into the database overriding values in the database.

# DART Fixtures
Fixtures are currently being used in two ways in DART. 
1. To load Biochem fixtures into mission databases.
    - Each 'mission' database has a full copy of the BioChem fixtures loaded into it to deal with mapping Dart sample types to BioChem datatypes.
2. To load default sample type mappings, file configurations, initial stations and geographic regions.

## BioChem Fixtures (local BioChem codes)
BioChem values, such as the BCDATACENTER values, are intended to be rarely updated, but may require updates if new values are added to the BioChem database. These fixtures reside in the core/fixtures/ folder. 

According to notes on the MS Access AZMP template, BioChem (BC) tables on the BC staging account are updated daily if there are new or updated values added to the main BioChem database. DART is being designed so that a user can enter Oracle details for a personal location to store tables outside of the BioChem staging account. To do this previously a user would have to copy the BC tables DART requires into their personal space, and then keep the tables up-to-date.

Instead DART now uses fixture files in the dart/bio_tables/fixtures/ directory. Upon starting with the start_dart.bat script DART will create the database and then load the fixtures, or update the fixtures if they've been updated in the GitHub Repo. To update these fixtures you must have a connection to the BioChem staging account. 
1. In the dart directory open a command line and use the `python -Xutf8 manage.py shell` command to start a local Django test server. 
******************************
**Note:**
The `-Xutf8` flag is very important to create fixture files that may contain unicode characters
******************************
2. Then use:  
```python
from bio_tables import sync_tables
sync_tables.sync_all()
```
3. If there are updates to the tables a new fixture file will be created, commit the new file to the master branch.
4. Users then starting the application using the start_dart.bat script will automatically download the new fixture though the `git pull origin master` command in the start_dart.bat and will load the fixtures in the update.bat script using the `python .\manage.py loaddata biochem_fixtures` command.

## updating the sync_tables.py script to add a BioChem Table

### Create the unmanaged model
The *unmanaged* table must be in the biochem\models.py file. These models are the tables as they appear on the Oracle DB account where the data is copied from  
To get an unmanaged model:
  1. Make sure you have connection details to the Biochem account and server where tables are being copied from
  2. Open a django shell with `python .\manage.py shell`
  3. Import the sync_tables library with `from bio_tables import sync_tables`
  4. run `sync_tables.connect('username', 'password', 'server_name', 'host_address', port_number)`  replacing the relevant connection data.  
    * sync_tables.connect is initialized to connect to an oracle database.
  5. run `sync_tables.inspect_db(tables=['table1', 'table2', 'etc'])` 
  6. Copy the class printed on the command line into the biochem\models.py file
  7. remove references to 'db_comments', which is unsupported by SQLite

### Create the bio_tables model
The bio_tables.models are local copies of the Oracle tables.  
Add the model to the bio_tables\models.py
  1. Copy the same model from biochem\models.py to bio_tables\models.py
  2. Remove the `class Meta:` reference from the bio_tables\models.py reference
  3. Rename the class to follow DART model conventions (camel case and singular reference)  
      e.g `Bcnatnltaxoncodes` becomes `BCNatnlTaxonCode`
  4. Add verbose names to each column
  5. Link columns to their respective references
      e.g `data_center_code = models.IntegerField()` should become `data_center_code = models.ForeignKey(BCDataCenter, on_delete=models.DO_NOTHING, related_name='taxon_codes', verbose_name=_("Data Center"))`

```python
class Bcnatnltaxoncodes(models.Model):
    national_taxonomic_seq = models.BigIntegerField(primary_key=True)
    data_center_code = models.IntegerField()
    tsn = models.BigIntegerField()
    taxonomic_name = models.CharField(max_length=100)
    best_nodc7 = models.BigIntegerField()
    authority = models.CharField(max_length=50, blank=True, null=True)
    collectors_comment = models.CharField(max_length=2000, blank=True, null=True)
    data_managers_comment = models.CharField(max_length=2000, blank=True, null=True)
    short_name = models.CharField(max_length=15, blank=True, null=True)
    tsn_itis = models.BigIntegerField(blank=True, null=True)
    aphiaid = models.BigIntegerField(blank=True, null=True)

    class Meta:
        managed = False
        db_table = 'BCNATNLTAXONCODES'
```
Becomes
```python
class BCNatnlTaxonCode(models.Model):
    national_taxonomic_seq = models.BigIntegerField(primary_key=True, verbose_name=_("Data Center"))
    data_center_code = models.ForeignKey(BCDataCenter, on_delete=models.DO_NOTHING, related_name='taxon_codes',
                                         verbose_name=_("Data Center"))
    tsn = models.BigIntegerField(verbose_name=_("TSN ID"))
    taxonomic_name = models.CharField(max_length=100, verbose_name=_("Taxonomic Name"))
    best_nodc7 = models.BigIntegerField(verbose_name=_("Best NODC7"))
    authority = models.CharField(max_length=50, blank=True, null=True, verbose_name=_("Authority"))
    collectors_comment = models.CharField(max_length=2000, blank=True, null=True, verbose_name=_("Collector Comment"))
    data_managers_comment = models.CharField(max_length=2000, blank=True, null=True,
                                             verbose_name=_("Data Manager Comment"))
    short_name = models.CharField(max_length=15, blank=True, null=True, verbose_name=_("Short Name"))
    tsn_itis = models.BigIntegerField(blank=True, null=True, verbose_name=_("TSN ITIS ID"))
    aphiaid = models.BigIntegerField(blank=True, null=True, verbose_name=_("APHIA ID"))
```

### Apply the bio_table migrations
1. Run make migrations on the bio_tables app `python .\manage.py makemigrations bio_tables`
2. Apply the migrations on the bio_tables app `python .\manage.py migrate bio_tables`

### Update the sync_tables.py script
1. find the sync_all() method
2. Add the bio_table to biochem mapping to the sync_list array. The mapping is a tuple where the first value is the model from bio_tables.models and the second value is the model from the biochem.models.

```python
def sync_all(force_create_fixture=False):
    sync_list = [
        (bio_models.BCDataCenter, biochem_models.Bcdatacenters),
        (bio_models.BCUnit, biochem_models.Bcunits),
        (bio_models.BCDataRetrieval, biochem_models.Bcdataretrievals),
        (bio_models.BCAnalysis, biochem_models.Bcanalyses),
        (bio_models.BCStorage, biochem_models.Bcstorages),
        (bio_models.BCSampleHandling, biochem_models.Bcsamplehandlings),
        (bio_models.BCPreservation, biochem_models.Bcpreservations),
        (bio_models.BCDataType, biochem_models.Bcdatatypes),
        (bio_models.BCNatnlTaxonCode, biochem_models.Bcnatnltaxoncodes),
        (bio_models.BCGear, biochem_models.Bcgears),
        (bio_models.BCSex, biochem_models.Bcsexes),
        (bio_models.BCLifeHistory, biochem_models.Bclifehistories),
        (bio_models.BCCollectionMethod, biochem_models.Bccollectionmethods),
    ]

    updated = force_create_fixture

    for sync_model in sync_list:
        updated = updated or sync(sync_model[0], sync_model[1], force_create_fixture)

    if updated:
        print("Exporting new fixture file")
        create_fixture()

```
3. Open a Django shell `python -Xutf8 .\manage.py shell` and run the sync command
*************************************************
**Important Note**  
The `-Xutf8` flag is important to convert unicode characters properly
*************************************************
```python
from bio_tables import sync_tables
sync_tables.connect( --connection details here-- )
sync_tables.sync_all()
```
4. Commit the updates to the GitHub repo

## Default Fixtures
Default fixtures are used as a way to configure the DART application. Normally defaults are provided in models (e.g core/models.py ElogFileConfiguration), but a fixture file can be placed in a dart/settings/ directory that can be used to provide organization specific defaults. For example DART requires specific fields are present when reading data from an Elog file. This is done by mapping from a required field to a named field in the log file (i.e lead_scientist --> PI). Not all organizations use the same labeling in their elog files so a DefaultElogConfiguration.json file can be created for an organization then placed in the dart/settings/ directory (ignored by git) where it will be loaded to modify the BIO specific defaults for Elog.