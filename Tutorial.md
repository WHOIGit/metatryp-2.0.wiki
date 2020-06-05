### Tutorial using pre-built marine microbial genome database:
1. Download the backup database file for the pre-built database the working directory: [Database File](https://github.com/WHOIGit/metatryp-2.0/raw/master/tutorial/metatryp2_db_prot.backup). 
2. Picking up after step 3 from the [Installation Instructions](https://github.com/WHOIGit/metatryp-2.0/wiki/Installation-Instructions), rebuild this database into the "metatryp2_proteins" empty database you just created. 
```
sudo -u postgres pg_restore  --dbname=metatryp2_proteins ./metatryp2_db_prot.backup
```
3. Test that the database was successfully built by listing all the taxa in the **Genomes** data category. (Schema to support the data categories **Specialized Assemblies** and **Meta-omic Assemblies** is also loaded into `metatryp2_proteins`; however, there is no pre-loaded sequence or taxonomic data for these data types.
```
./bin/list_taxons.sh
```
4. Can now query these genomes, or add to this database by following instructions in [Quick Usage Guide](https://github.com/saitomics/metatryp/wiki/Quick-Usage-Guide). 