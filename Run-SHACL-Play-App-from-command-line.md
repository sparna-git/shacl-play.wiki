## Download and Install

* Prerequisite :
  - you need Java 11 installed
  - for diagram generation, you need to have [Graphviz](https://graphviz.org/) installed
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

## Commands reference



### `analyze`

Analyses the content of an input SPARQL endpoint or RDF file to compute statistics based on an input SHACL file. The statistics computed and the number of instances of each class, the number of occurrences of each property shapes, and the number of distinct values for each property shapes.
The input SHACL file can be the one obtained from the `generate` command.

```
Analyzes an input dataset against a provided SHACL file, and counts the number of instances/occurrences of each NodeShapes / PropertyShapes in the dataset. Outputs a void:Dataset entity with partitions holding the count.
Usage: analyze [options]
  Options:
    -e, --endpoint
      URL of SPARQL endpoint to analyze (e.g. https://dbpedia.org/sparql). 
      Either endpoint or input needs to be specified.
    -i, --input
      Input data file to analyse. This can be repeated for multiple input 
      files, and can point to a directory. Either endpoint or input needs to 
      be specified. Excel files are also supported using xsls2rdf.
  * -o, --output
      Path where the statistics model will be written. The format of the file 
      is determined based on the file extension : '*.ttl, *.rdf, *.n3, *.nq, 
      *.nt, *.trig, *.jsonld'
    -os, --outputShapes
      Path where the shapes graph will be written. The shapes graph will be 
      enhanced by the statistical analysis process, with sh:in constraints 
      when a few values have been found i nthe statistics. This is optional: 
      if not provided, shapes will not be written back. The format of the file 
      is determined based on the file extension : '*.ttl, *.rdf, *.n3, *.nq, 
      *.nt, *.trig, *.jsonld'
  * -s, --shapes
      Path to the shapes file(s) against which the input data should be 
      analyzed, or URL of the shapes file. Excel files are also supported 
      using xsls2rdf.
    -sub, --subClassOf
      Use rdf:type/rdfs:subClassOf* (which is the correct SHACL semantic) when 
      counting instances instead of just rdf:type
      Default: false


```

Example usage:

```
java -jar shacl-play-app-0.8.0-onejar.jar analyze \
--shapes nakala-shacl-raw.ttl \
--endpoint https://www.nakala.fr/sparql \
--output nakala-statistics.ttl
```

### `doc`

Generates a documentation page from a SHACL input file, in HTML or PDF, in a given language. Same as https://shacl-play.sparna.fr/play/doc.

```
Generates a documentation page from a SHACL input file, in HTML or PDF, in a given language.
Usage: doc [options]
  Options:
    -d, --diagram
      Include main diagram at the top of the generated documentation.
      Default: false
    -h, --hide
      hide datatype properties.
      Default: false
    -m, --img
      Upload your logo on the document, local or through a link.
  * -i, --input
      Path to a input Shapes file, or directory containing multiple files. 
      Excel files are also supported using xsls2rdf.
  * -l, --language
      Language code to generate documentation in, e.g. 'en', 'fr', etc.
    -nsd, --noSectionDiagrams
      Set this parameter to remove entity diagrams for each section in the 
      generated documentation.
      Default: false
    -nuf, --noUnusedNodeShapeFilter
      Set this parameter to avoid filtering out unused node shapes from the 
      generated documentation
      Default: false
    -old, --oldVersion
      Use the old HTML layout to generate the documentation, instead of Respec 
      one 
      Default: false
  * -o, --output
      Path to an output file, with extension *.html or *.pdf or *.xml
    -w, --owl
      Path to a input OWL ontology file, or directory containing multiple 
      files. 
    -wt, --watch
      Monitor the input file and regenerate the output when it is modified.
      Default: false

```

### `draw`

Draw a UML diagram from a SHACL file. Same as https://shacl-play.sparna.fr/play/draw.

```
Draw a UML diagram from a SHACL file
Usage: draw [options]
  Options:
  * -i, --input
      Path to a input Shapes file, or directory containing multiple files. 
      Excel files are also supported using xsls2rdf.
  * -o, --output
      Path to an output file, with extension *.png or *.svg or *.pdf or 
      *.iuml. Can be repeated to generate multiple outputs.
    -s, --sub
      Set this option to include subClassOf links in the diagram, from 
      rdfs:subClassOf assertions. Defaults to false
      Default: false
    -wt, --watch
      Monitor the input file and regenerate the output when it is modified.
      Default: false
```



### `filter`

Removes property shapes from an input SHACL file, based on the usage statistics of the property. Properties used on less than 0.1% of the instance of the class are removed from the input SHACL file. This is useful to remove rarely used properties from the SHACL file.
The input SHACL file and the input statistics file can be the ones obtained from the `generate` and `statistics` commands.

```
Filters a shape model against a statistics file. Properties used less than 0.1% of the time will be removed from the SHACL file.
Usage: filter [options]
  Options:
    -d, --description
      Copies statistics on the description of shapes. Defaults to false
      Default: false
  * -o, --output
      Path where the statistics file will be written. The format of the file 
      is determined based on the file extension : '*.ttl, *.rdf, *.n3, *.nq, 
      *.nt, *.trig, *.jsonld'
  * -s, --shapes
      Path to the shapes file against which the input data should be analyzed. 
      Excel files are also supported using xsls2rdf.
  * -st, --statistics
      Path to the statistics file containing the void:triples count and 
      void:distinctObject count for each shapes
```

Example usage:

```
java -jar shacl-play-app-0.8.0-onejar.jar filter \
--shapes nakala-shacl-raw.ttl \
--statistics nakala-statistics.ttl \
--output nakala-shacl-filtered.ttl \
--description
```

### `generatecontext`

Generates a JSON-LD context file from a SHACL specification.

```
Generates a JSON-LD context from a SHACL file.
Usage: generatecontext [options]
  Options:
  * -i, --input
      Path to a input Shapes file, or directory containing multiple files. 
      Excel files are also supported using xsls2rdf.
  * -o, --output
      Path to an output file, with extension *.json
```

### `generate`

Generates the SHACL profile of an input knowledge graph, provided either as an input file or as a remote SPARQL endpoint.

```
Generates the SHACL profile of an input knowledge graph
Usage: generate [options]
  Options:
    -e, --endpoint
      URL of SPARQL endpoint to analyze (e.g. https://dbpedia.org/sparql). 
      Either endpoint or input needs to be specified.
    -exc, --exclude
      List of classes URI to be excluded from the analysis. If a class is in 
      this list, it will not be analyzed
    -inc, --include
      List of classes URI to be included in the analysis. Classes not in the 
      list will not be analyzed.
    -i, --input
      Input data file to analyse. This can be repeated for multiple input 
      files, and can point to a directory. Either endpoint or input needs to 
      be specified.
    -nl, --no-labels
      Set this option to avoid generating sh:name and rdfs:label on the 
      shapes. 
      Default: false
    -nc, --no-shclass
      Set this option to skip the computation of sh:class constraints
      Default: false
    -nd, --no-shdatatype
      Set this option to skip the computation of sh:datatype constraints
      Default: false
  * -o, --output
      Path where the SHACL file will be written. The format of the file is 
      determined based on the file extension : '*.ttl, *.rdf, *.n3, *.nq, 
      *.nt, *.trig, *.jsonld'
    -p, --prefix
      Namespace prefixes to be added to the output shapes, in the form 
      <key1>:<ns1> <key2>:<ns2> e.g. skos:http://www.w3.org/2004/02/skos/core# 
      dct:http://purl.org/dc/terms/ 
```

Example usage:

```
java -jar shacl-play-app-0.8.0-onejar.jar generate \
--endpoint https://www.nakala.fr/sparql \
--output nakala-shacl-raw.ttl \
--prefix edm:http://www.europeana.eu/schemas/edm/ \
--prefix schema:http://schema.org/ \
--prefix owl:http://www.w3.org/2002/07/owl# \
--prefix skos:http://www.w3.org/2004/02/skos/core# \
--prefix dct:http://purl.org/dc/terms/ \
--prefix xsd:http://www.w3.org/2001/XMLSchema# \
--prefix foaf:http://xmlns.com/foaf/0.1/ \
--prefix ore:http://www.openarchives.org/ore/terms/ \
--prefix geo:http://www.opengis.net/ont/geosparql# \
--prefix wgs84:http://www.w3.org/2003/01/geo/wgs84_pos#
```

### `infer`

Infer data based on the provided SHACL file containing rules, and writes the output in the given output file

```
Infer data based on the provided SHACL file containing rules, and writes the output in the given output file
Usage: infer [options]
  Options:
  * -i, --input
      Path to a local RDF file
  * -o, --output
      Path to the output file
  * -s, --shapes
      Path to an RDF file or directory containing the shapes definitions to 
      use, this can be repeated to merge multiple SHACL files. Excel files are 
      also supported using xsls2rdf.
```

### `jsonschema`

Generates a JSON schema from a SHACL specification

```
Generates a JSON schema from a SHACL specification
Usage: jsonschema [options]
  Options:
    -c, --contextPath
      Path to a *.json file containing an optional JSON-LD context to be taken 
      into account when generating the schema
  * -i, --input
      Path to a input Shapes file, or directory containing multiple files. 
      Excel files are also supported using xsls2rdf.
  * -o, --output
      Path to the output JSON schema file, with extension *.json
  * -u, --uris
      Node Shape URI that should be included at the root level of the 
      generated JSON schema. This parameter can be repeated.
```



### `owl2shacl`

Converts an OWL ontology into a SHACL file, in a specified 'conversion style'

```
Converts an OWL ontology into a SHACL file, in a specified 'conversion style'. See https://github.com/sparna-git/owl2shacl for more details.
Usage: owl2shacl [options]
  Options:
  * -i, --input
      Path to a local RDF file or directory. This can be repeated to read 
      multiple input files.
  * -o, --output
      Path to the output file
    -r, --rules
      Path to a local file, or a URL, holding the conversion rules to apply. 
      Overrides --style. The predefined styles read their rules from the main 
      branch of the owl2shacl repository over the network, so a conversion is 
      neither reproducible nor possible offline; supply the rules explicitly 
      to pin a known version, work without network access, or try rule changes 
      before they are published.
    -s, --style
      Style of conversion. Values can be 'OPEN', 'SEMICLOSED' or 'CLOSED'. 
      Defaults to 'OPEN'
      Default: OPEN
      Possible Values: [CLOSED, SEMICLOSED, OPEN]
```


### `report`

Serialize an RDF validation report into one or more output files. The format of the output files is determinedbased on the  file extension.

```
Serialize an RDF validation report into one or more output files. The format of the output files is determinedbased on the file extension.
Usage: report [options]
  Options:
  * -i, --input
      Path to local RDF file or directory containing validation report. This 
      can be repeated to read multiple input files.
  * -o, --output
      Path to the output files (possibly multiple)
    -s, --shapes
      Path to local RDF file or directory containing shapes. This can be 
      repeated to read multiple files.
```



### `shacl2sparql`

Generates SPARQL queries for dataset generation based on a SHACL input file

```    
Generates SPARQL queries for dataset generation based on a SHACL input file
Usage: shacl2sparql [options]
  Options:
  * -i, --input
      Path to the input SHACL file. Excel files are also supported using 
      xsls2rdf. 
  * -o, --output
      Path to the output directory where SPARQL queries will be written
    -to, --targetsOverride
      Path to an optional SHACL file overriding the targets of the main SHACL 
      file. If provided, the sh:target predicates of the input file will be 
      replaced by the sh:target from this file.
    -u, --unionQuery
      Set this parameter that the generated query should use a set of UNION 
      clauses rather than one query per paths
      Default: false
```

Example usage:

```
java -jar shacl-play-app-0.7.0-onejar.jar shacl2sparql \--input myShacl.ttl --output sparqlQueries --targetOverride myShaclForTargetOverride
```

For an example of a "targets override" parameter, see https://github.com/sparna-git/shacl-play/blob/master/shacl-sparql-query-gen/target-override-example/eli-ep_parliamentary-questions_2019.ttl

### `sparqlbatch`

Executes a set of SPARQL CONSTRUCT queries in batch against a SPARQL endpoint and outputs output in a single file

```  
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
java -jar shacl-play-app-0.7.0-onejar.jar sparqlbatch --queries sparqlQueries --output path/to/outputFile.ttl --endpoint http://localhost:7200/repositories/myRepo --prefix myShacl.ttl
```


### `validate`

Validates some input RDF data against the provided SHACL file, and writes the output in one or more output file. The format of the output file(s) is determined based on its file extension.

Synopsys :

```
    validate      Validates some input RDF data against the provided SHACL 
            file, and writes the output in one or more output file. The format 
            of the output file(s) is determined based on the file extension.
      Usage: validate [options]
        Options:
          -art, --avoidResolvingTargets
            Asks the SHACL validator to not compute explicitely the targets of 
            each shapes. When set, no validation message will be generated for 
            resources not targeted, or for shapes not targeting anything. 
            Defaults to false.
            Default: false
          -c, --copyInput
            Path to the file where the input should be copied to be examined
          -cd, --createDetails
            Asks the SHACL validator to create details for OrComponent and 
            AndComponents. Defaults to false.
            Default: false
          -x, --extra
            Extra data to use for validation - but not part of validated data 
            itself. Typically ontology file with subClassOf predicates. This 
            can be repeated.
        * -i, --input
            Path to a local RDF file, or directory containing multiple RDF 
            files. This can be repeated to read multiple input files (e.g. 
            data files + ontology file + vocabulary file)
          -ns, --namespaces
            Namespace prefixes, in the form <key1>,<ns1> <key2>,<ns2> e.g. 
            skos,http://www.w3.org/2004/02/skos/core# 
            dct,http://purl.org/dc/terms/ 
        * -o, --output
            Path to an output file. This can be repeated to serialize the 
            report in multiple output files. The format of the file is 
            determined based on the file extension : '*.html' for the HTML 
            report, '*-raw.html' for a raw listing of validation results, 
            '*-summary.html'  for a raw rendering of a summary of validation 
            results, '*.ttl' or '*.rdf' for an RDF serialisation of the 
            report, in Turtle or RDF/XML, '*.csv' for a CSV serilisation of 
            the validation results 
        * -s, --shapes
            Path to an RDF file or directory containing the shapes definitions 
            to use, this can be repeated to merge multiple SHACL files.

```

Example usage:

```
java -Xmx9g -Xms6g -jar shacl-play-app-0.10.0-onejar.jar validate \
--input quads \
--input shacl-casemates-bo.ttl \
--shapes shacl-casemates-bo.ttl \
--output casemates-bo-shacl-report.ttl \
--output casemates-bo-shacl-report.html \
--output casemates-bo-shacl-report-summary.html \
--copyInput casemates-bo.ttl \
--namespaces \
 ccby40,http://creativecommons.org/licenses/by/4.0/ \
 dcterms,http://purl.org/dc/terms/ \
 foaf,http://xmlns.com/foaf/0.1/ \
 owl,http://www.w3.org/2002/07/owl# \
 prov,http://www.w3.org/ns/prov# \
 skos,http://www.w3.org/2004/02/skos/core# \
 skosxl,http://www.w3.org/2008/05/skos-xl# \
 xsd,http://www.w3.org/2001/XMLSchema# \
>> validate.log
```
