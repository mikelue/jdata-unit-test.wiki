### Value Injection
* The loading of YAML doesn't process value injection or variable injection.
* The processing of value injection is delayed(lazily) until the SQL need to be prepared.