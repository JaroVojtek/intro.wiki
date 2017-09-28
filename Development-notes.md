# Dev notes

#### naming convention: 
   - used in 'kep' parser specification extensively
   - descrition/tree dictionaries:
      - [ ] varname-description
      - [ ] units-description 
      - [ ] section-varname    

#### scheduler: 
   - discussed, does not exist
   - needs parser json (2) + db (3) + scheduling rules 

#### charts

> making standartised charts for fronends and user notebooks and injecting them across project


#### dataset basis

> what is the minimum number of variables to keep in basis to reproduce end-user dataset (involves levelising rates and 
> separating nominal and real variables), abstracting form rounding error and annual revisions; will be an input to seasonal 
> adjustment and API interface planning, see below

#### seasonal adjustment
> explore techniques and establish own procedure + variable naming + point of injection in dataflow 

# Mostly done

#### parsers: migrate after templating
  - [x] make list of parsers 
  - [x] common parser interface 
  - [ ] common components (eg. download)
  - [x] description template
  - [x] separtate API keys from code


#### github org migration

See [issues](https://github.com/mini-kep/intro/issues?utf8=%E2%9C%93&q=is%3Aissue%20is%3Aopen%20migration)
about moving various repos to here, adjusting frontend app and urls in access examples. 
