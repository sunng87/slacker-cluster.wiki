# Version History

## 0.13.0

Released on 2015-10-13

* You can set some server specific data for client grouping function to choose server
* Made slacker a runtime dependency, remember to add slacker explicitly in your `project.clj`
* Large default zookeeper session timeout
* Fixed zookeeper timeout issue
* Fixed ephemeral node issues

## 0.12.0

* Moved zookeeper client to Apache Curator, fixed emerphal node missing issue
* Leader election, `:leader` grouping