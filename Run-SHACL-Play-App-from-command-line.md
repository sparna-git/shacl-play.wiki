## Download and Install

* Prerequisite : you need Java 11 installed
* Download the file **shacl-play-app-X.Y.Z-onejar.jar** from the [release section](https://github.com/sparna-git/shacl-play/releases)
* Open a command line and run `java -jar shacl-play-app-X.Y.Z-onejar.jar`, you should get the full synopsis of all possible commands with their options.

## General Synopsis

The general synopsis of the command is the following :

```
java -jar shacl-play-app-X.Y.Z-onejar.jar <command> <options>
```

## Getting help on a specific command

To get help on a specific command, run

```
java -jar shacl-play-app-X.Y.Z-onejar.jar <command> --help
```

## Typical validation script

A typical run to validate some input data against a SHACL file and generate both an HTML report and the raw RDF validation report is the following :

```
java -jar shacl-play-app-X.Y.Z-onejar.jar validate \
--input <path/to/input.rdf> \
--shapes <path/to/shapes.ttl> \
--output validation-report.html \
--output validation-report.ttl
```

## The `validate` command

Validates some input RDF data against the provided SHACL file, and writes the output in one or more output file. The format of the output file(s) is determined based on its file extension.

Synopsys :

```
Usage: validate [options]
  Options:
    -c, --copyInput
      Path to the file where the input should be copied to be examined
    -cd, --createDetails
      Asks the SHACL validator to create details for OrComponent and 
      AndComponents. Defaults to false.
      Default: false
    -x, --extra
      Extra data to use for validation - but not part of validated data 
      itself. Typically ontology file with subClassOf predicates
  * -i, --input
      Path to a local RDF file. This can be repeated to read multiple input 
      files (e.g. data files + ontology file + vocabulary file)
  * -o, --output
      Path to an output file. This can be repeated to serialize the report in 
      multiple output files. The format of the file is determined based on the 
      file extension : '*.html' for the HTML report, '*-raw.html' for a raw 
      listing of validation results, '*-summary.html'  for a raw rendering of 
      a summary of validation results, '*.ttl' or '*.rdf' for an RDF 
      serialisation of the report, in Turtle or RDF/XML, '*.csv' for a CSV 
      serilisation of the validation results 

  * -s, --shapes
      Path to an RDF file containing the shapes definitions to use
    -ns
      Namespace prefixes, in the form <key1>,<ns1> <key2>,<ns2> e.g. 
      skos,http://www.w3.org/2004/02/skos/core# dct,http://purl.org/dc/terms/

```

## The `owl2shacl` command

Converts an OWL ontology into a SHACL file, in a specified 'conversion style'

```
Usage: owl2shacl [options]
  Options:
  * -i, --input
      Path to a local RDF file or directory. This can be repeated to read 
      multiple input files.
  * -o, --output
      Path to the output file
    -s, --style
      Style of conversion. Defaults to 'SIMPLE'
      Default: SIMPLE
      Possible Values: [CLOSED_FLATTEN, CLOSED_IGNOREDPROPERTIES, SIMPLE]
```

## The `shacl2sparql` command

```
    shacl2sparql      Generates SPARQL query for dataset generation based on a SHACL input file
      Usage: shacl2sparql [options]
        Options:
        * -i, --input
            Path to the input SHACL file
        * -o, --output
            Path to the output directory where SPARQL queries will be written
          -to, --targetsOverride
            Path to an optional SHACL file overriding the targets of the main 
            SHACL file. If provided, the sh:target predicates of the input 
            file will be replaced by the sh:target from this file.
```

Example usage:

```
java -jar shacl-play-app-0.6-onejar.jar shacl2sparql --input myShacl.ttl --output sparqlQueries --targetOverride myShaclForTargetOverride
```

For an example of a "targets override" parameter, see https://github.com/sparna-git/shacl-play/blob/master/shacl-sparql-query-gen/target-override-example/eli-ep_parliamentary-questions_2019.ttl

## The `sparqlbatch` command

```
    sparqlbatch      Executes SPARQL queries in batch against a SPARQL endpoint and outputs single output file
      Usage: sparqlbatch [options]
        Options:
        * -e, --endpoint
            SPARQL endpoint URL to which the queries will be sent
        * -o, --output
            Path to the output directory where the result file will be written
          -p, --prefixesFile
            Path to the input RDF (SHACL) file to read prefixes from. If not 
            provided, no prefix declarations will be set in the output file
        * -q, --queries
            Path to the input directory containing SPARQL CONSTRUCT files

```

Example usage:

```
java -jar shacl-play-app-0.6-onejar.jar sparqlbatch --queries sparqlQueries --output path/to/outputFile.ttl --endpoint http://localhost:7200/repositories/myRepo --prefix myShacl.ttl
```