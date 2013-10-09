_Quick notes about Paco releases. Mostly focused on branches._

# Introduction

['develop'](https://github.com/google/paco/tree/develop) is our integration branch for Android and Server. It is the stable version of what's in prod._  
['ios-init'](https://github.com/google/paco/tree/ios-init) is our integration branch for iOS at the moment. It is the stable head of ios development._  
['master'](https://github.com/google/paco/tree/master) will be used to merge releases.  

Other branches will be used for features. 

### To add features to Paco
1. Pick a feature off the issue tracker
1. clone the 'develop' branch
1. modify code to implement change. Observe the appropriate [style guide](Style-Guides)
1. unit test code using JUnit
1. then send us a pull request
