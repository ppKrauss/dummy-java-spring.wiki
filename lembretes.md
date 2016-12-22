
## More roo
* classic Access app [northwind](https://github.com/spring-projects/spring-roo/blob/master/runtime/classpath/src/main/resources/northwind-multimodule.roo)

## UML diagrams of the Roo project

* spring-roo-2.0:

  * [view-generation-architecture](https://raw.githubusercontent.com/spring-projects/spring-roo/master/devel-resources/schemas/spring-roo-2.0-view-generation-architecture.png)


## IDEA, install
```
cd bin
./idea.sh
sudo chown peter:peter -R idea-IU-163.7743.44/
```

## Optional to /usr/local


```sh
mkdir /usr/local/java_roo
cd /usr/local/java_roo
wget -c http://spring-roo-repository.springsource.org.s3.amazonaws.com/release/ROO/spring-roo-1.3.2.RELEASE.zip
unzip spring-roo-1.3.2.RELEASE.zip
mv spring-roo-1.3.2.RELEASE spring-roo-1.3.2
sudo ln -s /usr/local/java_roo/spring-roo-1.3.2/bin/roo.sh /usr/bin/roo
rm *.zip  # optional
```
