Fixtures are a method that can be used in Django to load default data into a database. 

# Create a fixture file (dumpdata)
To create a fixture use the Django command `python -Xutf8 manage dumpdata --indent 4 [your model] -o [file name].json`, this will dump data in the exiting database to a JSON (JavaScript Object Notation) file that can then be loaded into other database with a model matching the 'your model' part of the command. 
********************************
**Note:**
When dumping data using this method the `-Xutf8` flag is **very** important to avoid issues with character encodings
********************************
# Load data from a fixture (loaddata)
To load data from a fixture file use the Django command `python manage loaddata [file name]`, if the JSON file is in a Django fixture directory the fixture will be loaded into the database overriding values in the database.

# DART Fixtures
Fixtures are being used in two ways currently in DART. 

## BioChem Fixtures (local BioChem codes)
BioChem values, such as the BCDATACENTER values, are intended to be rarely updated, but may require updates if new values are added to the BioChem database. These fixtures reside in the core/fixtures/ folder. 

According to notes on the MS Access AZMP template BioChem (BC) tables on the BC Staging account are updated daily if there are new or updated values added to the main BioChem database. DART is being designed so that a user can enter Oracle details for a personal location to store tables outside of the BioChem staging account. To do this previously a user would have to copy the BC tables DART requires into their personal space, and then keep the tables up-to-date.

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
The *unmanaged* table must be in the biochem\models.py file. To get an unmanaged model:
  1. Make sure you have connection details to the Biochem account and server tables are being copied from
  2. Open a django shell with `python .\manage.py shell`
  3. Import the sync_tables library with `from bio_tables import sync_tables`
  4. run `sync_tables.connect('username', 'password', 'server_name', 'host_address', port_number)`  replacing the relevant connection data.  
    * sync_tables.connect is initialized to connect to an oracle database.
  5. run `sync_tables.inspect_db(tables=['table1', 'table2', 'etc'])` 
  6. Copy the class printed on the command line into the biochem\models.py file
  7. remove references to 'db_comments', which is unsupported by SQLite

### Create the bio_tables model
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
1. Copy one of the sync_[table name] methods
2. Rename the method for the new table
3. Update the field map   
   * The field map is an array of pairs or single strings describing how the bio_table model fields map to the biochem model fields. 
   * The primary key doesn't need to be mapped.
   * Foreign keys for bio_table fields must end in '_id' and should be linked via a pair
       e.g `('data_center_code_id', 'data_center_code')`
   * otherwise if the field names are the same in both models only the name is required
4. update the references the bio_table model and the biochem model

```python
def sync_taxon_codes(force_create_fixture=False):
    field_map = [('data_center_code_id', 'data_center_code'), 'tsn', 'taxonomic_name', 'best_nodc7', 'authority',
                 'collectors_comment', 'data_managers_comment', 'short_name', 'tsn_itis', 'aphiaid']

    bio_table_model = bio_models.BCNatnlTaxonCode
    biochem_model = biochem_models.Bcnatnltaxoncodes

    return sync(bio_table_model, biochem_model, field_map, force_create_fixture)
```
5. Locate the `sync_all` function and add the new sync_[table name] function to the fixture_method list
```python
def sync_all(force_create_fixture=False):
    updated = force_create_fixture
    fixture_methods = [sync_data_centers(), sync_units(), sync_data_retrievals(), sync_analysis(), sync_storage(),
                       sync_sample_handeling(), sync_preservation(), sync_data_types(), sync_taxon_codes()]

    for method in fixture_methods:
        updated = updated or method

    if updated:
        print("Exporting new fixture file")
        create_fixture()
```
6. Open a Django shell `python -Xutf8 .\manage.py shell` and run the sync command
*************************************************
**Important Note**  
The `-Xutf8` flag is important to convert unicode characters properly
*************************************************
```python
from bio_tables import sync_tables
sync_tables.connect( --connection details here-- )
sync_tables.sync_all()
```
7. Commit the updates to the GitHub repo

## Default Fixtures
Default fixtures are used as a way to configure the DART application. Normally defaults are provided in models (e.g core/models.py ElogFileConfiguration), but a fixture file can be placed in a dart/settings/ directory that can be used to provide organization specific defaults. For example DART requires specific fields are present when reading data from an Elog file. This is done by mapping from a required field to a named field in the log file (i.e lead_scientist --> PI). Not all organizations use the same labeling in their elog files so a DefaultElogConfiguration.json file can be created for an organization then placed in the dart/settings/ directory (ignored by git) where it will be loaded to modify the BIO specific defaults for Elog.