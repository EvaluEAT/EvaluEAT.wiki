Entity schema of application is defined in [entity_schema.jh](https://github.com/EvaluEAT/EvaluEAT/blob/master/entity_schema.jh), which is a JDL file, for further information please see [the reference](https://www.jhipster.tech/jdl/).

From this schema JHipster can generate necessary screens, model classes in Spring boot and angular, database tables, liquibase changesets, APIs etc.

### Workflow of modification

1. Modify _entity_schema.jh_
1. For each entity the parent microservice should be defined.
1. Execute `jhipster import-jdl entity_schema.jh` in core (EvaluEAT) directory
1. Execute `jhipster import-dl <path-to-entity-schema.jh>` in other microservice directories (like EvaluEATgateway). So the same file will be used by all services.