Welcome to the hokuto-no-ken-api wiki!

## psycopg2

The Flask application that creates the REST API uses Flask-SQLAlchemy to connect to a PostgreSQL database on a AWS RDS instance. SQLAlchemy can use several drivers to connect to PostgreSQL. I used psycopg2. 

Usually SQLAlchemy would be able to connect to a PostgreSQL database with the [psycopg2 adapter](https://docs.sqlalchemy.org/en/13/dialects/postgresql.html#module-sqlalchemy.dialects.postgresql.psycopg2). However this would not work on AWS Lambda, because the [AMI (Amazon Machine Image)](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AMIs.html) where the lambda gets executed lacks the PostgreSQL libraries required for psycopg2 to work. More precisely, psycopg2 is basically a wrapper around the C library libpq, which in general is dynamically linked when compiled. On AWS Lambda psycopg2 doesn't work if libpq was dynamically linked, and it requires that libpq was statically linked instead.

There are quite a few options to address this issue are:

1. download both the PostgreSQL source code and psycopg2, compile them (statically linking libpq), and include this custom compiled psycopg2 in the lambda package uploaded by Zappa (see [here](https://evol-monkey.blogspot.com/2019/06/accessing-postgresql-data-from-aws.html) if you want to follow this route);
1. install [psycopg2-binary](https://github.com/psycopg/psycopg2#installation), which does not require a compiler nor external libraries;
1. Do not include psycopg2 and add a lambda layer instead.

Option 3 is hands down the best one: not including psycopg2 saves space for the deployment package, and a lambda layer can be reused across multiple projects.

As far as I know, the only requirements for the lambda to use a lambda layer are:

- the lambda layer and the lambda must be in the same region
- the lambda must have the necessary permissions to get the version of the lambda layer specified by the ARN

To add the lambda layer for psycopg2: `Layers => Add Layer => Provide a layer version ARN` and copy-paste this ARN.

```
arn:aws:lambda:eu-central-1:898466741470:layer:psycopg2-py37:6
```
