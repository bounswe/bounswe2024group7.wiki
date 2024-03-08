# What is SPARQL?
***
SPARQL is basically a query language for RDF(Resource Description Framework), which is a directed, labeled graph data format for representing information in the Web. Regardless of the storage place of data is natively as RDF or viewed as RDF via middleware, SPARQL is able to express queries among different data sources.  SPARQL also supports aggregation, subqueries, negation, creating values by expressions, extensible value testing, and constraining queries by source RDF graph. The results of SPARQL queries can be result sets or RDF graphs.
***

# Why Use SPARQL?

**SPARQL** stands out among other query languages due to its utilization of RDF features.

- **Semantic querying:** SPARQL queries are centered on what the user wants to know from the data, rather than how the data is structured.

- **Flexibility:** SPARQL operates on RDF graphs, allowing users to query interconnected data represented as subject-predicate-object triples. This graph-based approach allows for flexible querying of diverse datasets. It's also easier to make live changes to an RDF store without any downtime or redesign.

- **Ease of use:** SPARQL allows users to start working with different data sources right away, without having to map data sources and write new schemas.

- **Extensibility:** SPARQL can be extended by creating functions to be used with the `BIND` operator. These functions can be implemented in SPARQL itself or in other programming languages such as JavaScript, Python, or Java.

- **Standardization:** The **World Wide Web Consortium (W3C)** is responsible for maintaining the RDF and SPARQL specifications. The level of standardization of implementations using RDF and SPARQL is quite high. This ensures compatibility between different data stores because they all speak the same language.

- **Integration:** RDF stores are typically queried over HTTP, making it very easy to integrate them into service architectures.


# How to Make Simple Queries in SPARQL?
***
* Generally, a SPARQL query contain a set of triple patterns called a basic graph pattern. 
* These triple patterns are like RDF but each of the subject, predicate and object may be a variable.
* An example of a very simple SPARQL query would be the query below:
    ```sparql
    SELECT ?title
    WHERE
    {
     <http://example.org/book/book1> <http://purl.org/dc/elements/1.1/title> ?title_ .
    }
    ```
     with the data:
    ```sparql
    <http://example.org/book/book1> <http://purl.org/dc/elements/1.1/title> "SPARQL Tutorial"
    ```
    would give the result:
   |       title       |
   |-------------------|
   | "SPARQL Tutorial" |

* If there are more than one solution, the result of a SPARQL query will be a solution sequence. This sequence is not just an arbitrarily found solution, yet it corresponds to the ways that the graph pattern of the query matches the data. For instance, the query:
    ```sparql
    PREFIX foaf:   <http://xmlns.com/foaf/0.1/>
    SELECT ?name ?mbox
    WHERE
    { 
      ?x foaf:name ?name .
      ?x foaf:mbox ?mbox 
    }
    ```
   with the data :
   ```sparql
   @prefix foaf:  <http://xmlns.com/foaf/0.1/> .
   _:a  foaf:name   "Johnny Lee Outlaw" .
   _:a  foaf:mbox   <mailto:jlow@example.com> .
   _:b  foaf:name   "Peter Goodguy" .
   _:b  foaf:mbox   <mailto:peter@example.org> .
   _:c  foaf:mbox   <mailto:carol@example.org> .
   ```
   would give the result:
   | name                | mbox                           |
   |---------------------|-------------------------------|
   | "Johnny Lee Outlaw" | <mailto:jlow@example.com>     |
   | "Peter Goodguy"     | <mailto:peter@example.org>    |


# Additional Resources and References
***
* https://www.w3.org/TR/sparql11-query/
* https://cambridgesemantics.com/blog/semantic-university/learn-sparql/
* https://www.researchgate.net/publication/342410815_Advantages_of_SPARQL_over_SQL
* https://en.wikipedia.org/wiki/SPARQL
* https://base22.com/blog/debunking-the-similarities-between-sparql-sql/