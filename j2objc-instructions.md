The hope is that with j2objc we can use the Java model objects in Shared/src/ to generate the Objective-C classes for the experiment definition and the generic algorithms for schedule generation and server communication.

[j2objc.org](j2objc.org) is the home j2objc.

We have a branch off of develop called j2objc which is mostly set up.

It includes the j2objc build rules and search path configs in XCode.

It needs one manual step. Insert a j2objc library in the Shared root folder. This is a gigantic library and caused us to cross the Github project size limit, so, for now we don't check it in.

We are currently using the HambroPerks fork of j2objc because it already includes the joda-time library transpilation. Joda is the only dependency in the Shared/src codebase but we use it extensively in schedule generation.

The Hambroperks fork is here: https://github.com/hambroperks/j2objc.

Clone it build it and put the dist directory in Shared directory with the name 'j2objc'. To be clearer the tree will look like the following

`paco`
`|`
`--Paco-iOS`
`|`
`-- Shared`
  `|`
  `-- j2objc`
    `|`
    `-- j2objc, etc..`
  `|`
  `__ j2objcprefixes.properties`
  `|`
  `-- src`
    `|`
    `-- com/pacoapp/paco/...`
  

There is one test class now in the PacoTest folder of the iOS project that tests the generated classes. It is just a sanity check of some basic constructions. The Java src files are added to the XCode project as sources and the transpiled classes are added to the derived files directory with the other built files (Objective C, etc..).


Configuring transpiled symbol names: In the Shared folder, there is a j2objc configuration file, called j2objprefixes.properties. Here we define the transpilation customizations. For instance, this sets the class prefix for all Java transpiled classes for the package com.pacoapp.paco to be 'PA'. 

Ideally, we want to use transpiled classes to keep from having to write Java, Objective-C, and Javascript classes for the model and the scheduling algorithms etc.. However, it is an open question if working in code with the transpiled symbols would be cumbersome or if it will be acceptable. We can configure the naming conventions to some degree, as above, and the j2objc team says that they are still working on naming conventions and are open to comments.