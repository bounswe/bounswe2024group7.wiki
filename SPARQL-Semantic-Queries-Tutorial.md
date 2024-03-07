# What is SPARQL?
***
SPARQL is basically a query language for RDF(Resource Description Framework), which is a directed, labeled graph data format for representing information in the Web. Regardless of the storage place of data is natively as RDF or viewed as RDF via middleware, SPARQL is able to express queries among different data sources.  SPARQL also supports aggregation, subqueries, negation, creating values by expressions, extensible value testing, and constraining queries by source RDF graph. The results of SPARQL queries can be result sets or RDF graphs.
***
# How to Make Simple Queries in SPARQL?
***
* Generally, a SPARQL query contain a set of triple patterns called a basic graph pattern. 
* These triple patterns are like RDF but each of the subject, predicate and object may be a variable.
* An example of a very simple SPARQL query would be the query below: \
    _SELECT ?title_ \
    _WHERE_ \
    _{_ \
      _<http://example.org/book/book1> <http://purl.org/dc/elements/1.1/title> ?title_ . \
    _}_ \
     with the data \
_<http://example.org/book/book1> <http://purl.org/dc/elements/1.1/title> "SPARQL Tutorial"_  \
will only find **title** as `SPARQL Tutorial` \
* If there are more than one solution, the result of a SPARQL query will be a solution sequence. This sequence is not just an arbitrarily found solution, yet it corresponds to the ways that the graph pattern of the query matches the data. For instance, the query: \
    _PREFIX foaf:   <http://xmlns.com/foaf/0.1/>_ \
    _SELECT ?name ?mbox_ \
    _WHERE_ \
      _{ ?x foaf:name ?name ._ \
        _?x foaf:mbox ?mbox }_ \
for the data : \
_@prefix foaf:  <http://xmlns.com/foaf/0.1/> ._ \
__:a  foaf:name   "Johnny Lee Outlaw" ._ \
__:a  foaf:mbox   <mailto:jlow@example.com> ._ \
__:b  foaf:name   "Peter Goodguy" ._ \
__:b  foaf:mbox   <mailto:peter@example.org> ._ \
__:c  foaf:mbox   <mailto:carol@example.org> ._ \
would give the result: \
_name: "Johnny Lee Outlaw", mbox: <mailto:jlow@example.com>_, and \
_name: "Peter Goodguy", mbox: <mailto:peter@example.org>_.

# Additional Resources and References
***
* https://www.w3.org/TR/sparql11-query/
* https://cambridgesemantics.com/blog/semantic-university/learn-sparql/