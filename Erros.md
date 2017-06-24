* No ubuntu 17.04 tive problemas ao executar o **bundle install**:
> An error occurred while installing nio4r (1.2.1) ubuntu


Corrigi com isso:
`sudo apt-get install ruby-dev zlib1g-dev liblzma-dev`

* Se der problema com o activesupport ao tentar dar **bundle install**, olhar este link:
https://stackoverflow.com/questions/41757144/your-bundle-is-locked-to-rake-12-0-0-but-that-version-could-not-be-found-in-a

## Postgres

> PG::ConnectionBad: FATAL:  password authentication failed for user "postgres"

Corrigi com: https://stackoverflow.com/questions/12720967/how-to-change-postgresql-user-password

