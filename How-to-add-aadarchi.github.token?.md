`GithubProducer` class in `Github SCM Handler` load api client in initialization.
You have to define the property `CONFIG_GITHUB_PROPERTY`. 
This github token is set through `aadarchi.github.token` system property.

To define this property, you have to : 
*  generate an access token on github
*  add your access token on settings.xml



**##First step : Generate your personal access token on github**

In github, go to : 
* Settings 
* Developer settings 
* Personal access tokens 
* generate a new token: 
give a description name and select the scope you want to use.

[Create a personal access token](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token)

**## Second step : Add your personal access token in your settings.xml**

Your settings.xml can be in : 
 - ${maven.home}/conf/settings.xml
 - ${user.home}/.m2/settings.xml

To find which settings.xml file is used, you can run  `mvn -X clean | grep "settings"` command line.
To find effective settings, you can run `mvn help:effective-settings` command line.

[settings.xml in Maven](https://www.baeldung.com/maven-settings-xml)
 
If you don't have a settings.xml file, you can create it through your pom.xml: 
Right click to your pom.xml -> go to Maven -> create settings.xml.

* In **profile** section : create a profile `aadarchi.github.token`
* in **server** section : add  your id(profile name), username, and your personal access token in **password**
* In **activeProfiles** section : activate your `aadarchi.github.token` profile

Example of settings.xml : 

    <?xml version="1.0" encoding="UTF-8"?>
    <settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0 http://maven.apache.org/xsd/settings-1.0.0.xsd">

      <servers>
         <server>
            <id>aadarchi.github.token</id>
            <username>your username</username>
            <password>your token</password>
        </server>
      </servers>

      <profiles>
          <profile>
            <id>aadarchi.github.token</id>
            <activation>
                <jdk>your jdk version</jdk>
            </activation>
          </profile>
      </profiles>

      <activeProfiles>
         <activeProfile>aadarchi.github.token</activeProfile>
      </activeProfiles>
    </settings>


> [settings.xml details](https://maven.apache.org/settings.html)
