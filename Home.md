# Welcome 
Welcome to the gradle-javacard-plugin wiki!

## Plugin Usage
The following snipped shows a simple `build.gradle` project build scripts that applies the plugin on a small library like project.

    plugins {
        id 'com.github.crici.javacard'
    }
    
    model {
        components {
            acmelib(JavacardLibrarySpec) {
                packageName       'com.acme.acmelib'
                packageAid        '01020304050001'
                packageApiVersion '1.0'
            }    
        }
    }

The plan of this plugin development is that this snippet will be sufficient to 
*    Compile the Java sources of the Javacard library.
*    Call the Oracle Javacard `converter` to create `EXP`, `CAP` and optionally `JCA` files of the _acmelib_.
