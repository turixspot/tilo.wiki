# Tilo - time logging made easy

**Tilo** is an open source time tracking solution for your company, project or personal use.

![](https://github.com/turixspot/tilo/blob/master/src/main/wiki/tilo-timecard.png)

## Resources
* [Introduction](http://www.turix.com.ar/tilo/)
* [Quickstart](/turixspot/tilo/wiki/Quickstart)
* [One year free at Amazon](/turixspot/tilo/wiki/One-year-free-at-Amazon)

## Installing

* Install and configure [Elastic Search](https://www.elastic.co/downloads/elasticsearch)
* Install and configure [Wildfly](http://wildfly.org/downloads/)
* Download latest Tilo release
* Extract the configuration file.
```bash
    jar xvf tilo.war WEB-INF/classes/elasticsearch.yml
```
* Modify elasticsearch.yml file to pint to your existent elastic search installation `client.transport.init: ["{{yourserver}}:9300"]`
* Update the configuration file.
```bash
    jar uvf tilo.war WEB-INF/classes/elasticsearch.yml
```
* Deploy Tilo
```bash
    $WILDFLY_HOME/bin/jboss-cli.sh --connect --command="deploy --force [PATH_TO_WAR]"
```
* Create your administrative user.
```bash
curl -XPUT 'http://localhost:9200/users/user/admin@yourorganization.com' -d '{
    "id" : "admin@yourorganization.com",
    "name" : "Administrator",
    "roles" : ["administrator"],
    "password" : "admin"
}'
```
* You are now ready to start using Tilo at http://yourwildflyserver:8080/tilo/

## Modifying

If you want to modify how Tilo is implemented, click the "Fork" button in the top-right corner of this page, and then clone your fork from the command line by replacing *username* with your GitHub username:

```bash
git clone git://github.com/username/tilo.git
```