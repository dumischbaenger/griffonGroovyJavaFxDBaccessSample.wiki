This is just a tutorial application. It is a quite basic and simple contact manager.

My goals are:
* learn Groovy
* learn JavaFX 
* learn the Griffon framework
* use data binding
* use JPA/Hibernate with Groovy

# Preparations

The first thing is to get the IDE up and running. I use eclipse so there is no perfect "works out of the box" experience.

> Eclipse IDE for Java Developers
> Version: Oxygen.2 Release (4.7.2)

## Groovy Plugin

The Groovy plugin for eclipse is [here](https://github.com/groovy/groovy-eclipse/wiki) available. 

> Groovy compiler 2.4.13.

Attention! There is a [regression](https://github.com/groovy/groovy-eclipse/issues/370) with greclipse and buildship (gradle plugin) at the moment (2018-07-24).

## Sdkman

The next step was the installation of [sdkman](https://sdkman.io/). Sdkman is a tool that allows you to install different JDKs on a host. It enables you to switch between OpenJDK versions, Oracle JDK versions, ... within seconds. I wanted to use Oracle JDK without interfering with the OpenJDK installed as default on Suse Tumbleweed. Oracle JDK brings JavaFX. Unfortunately there is not OpenFx package for Suse Tumbleweed.

BTW: Sdkman supports a bunch of other tools as they are: Gradle, Grails, ...

## lazybones

[Lazybones](https://github.com/pledbrook/lazybones) is a project and code generator for different tools and frameworks. You can install it with sdkman.



### Installation

Install Lazybones with sdkman:

`sdk install lazybones 0.8.3`


### Configuration

Lazybones needs extra proxy settings. Apart from that it needs the URL to find the griffon templates. You can enter this information in  "$HOME/.lazybones/config.groovy":

`systemProp {`
    `http {`
        `proxyHost = "proxy"`
        `proxyPort = 3128`
    `}   `
    `https {`
        `proxyHost = "proxy"`
        `proxyPort = 3128`
    `}   `
`}`

`bintrayRepositories = [ `
    `'griffon/griffon-lazybones-templates',`
    `'pledbrook/lazybones-templates'`
`]`
