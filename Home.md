
![Headline](https://github.com/shoaib333/OPC-UA/blob/master/Images/Title.png)

# Getting Started with OPC-UA Industry 4.0 Protocol (Open62541)

OPC-UA is considered as the go-to Industry 4.0 Protocol for Horizontal and Vertical Communications. Here is the quick guide on how you can quickly model your system in the OPC-UA and build the software quickly.

Following are the steps involved in building a Client/Server application using OPC-UA:

### 1. Modelling of the Physical Process (XML Model)
### 2. Generating OPC-UA compatible C Source Code of the Physical Model
### 3. Integrating the Model onto the OPC-UA Server
### 4. Simple Client Application to explore Server Address-Space
Let's discuss them one by one.

# 1. Modelling of the Physical Process (XML Model)
There are many modelling software available that you can use to Model your physical system. Here, I am going to use open source modeller i.e. FreeOPCUA-Modeler. This is developed in python and very handy in quickly realizing the model. Also, there are no nodes limits for the model as with many free tools available.

## Installation Process [1]

**Note:** PyQT 5, Python 3.6+ is required.

**Linux:** Make sure python 3.6+ and python-pip is installed

```
> pip3 install opcua-modeler
> opcua-modeler
```

**Windows:**
Install winpython https://winpython.github.io/
```
> pip install pyQt5
> pip install opcua-modeler
> YOUR_INSTALL_PATH\Python\Python35Python\Python35-32\Scripts\opcua-modeler.exe
```

### Modelling Physical Process with FreeOpcUa-Modeler
FreeOpcUa-Modeler default interface looks like as shown in the following picture. 


![Modeler](https://github.com/shoaib333/OPC-UA/blob/master/Images/0.jpg)


You have different sections where you can control different properties. On the top left, you have "Node Sets", this refers to OPC-UA Schema that will be used to validate your Model. At "Attributes Editor" you can manage all nodes and edit their properties. At Root folder, we can manage our model and add modify nodes at the actual model.

**Note:** I will use Boiler as an example. Let's assume we have a Boiler with two sensors; pressure and temperature sensor.

You can click on "New" to create an empty project with default parameters. You will see new Objects. Under the object "Root" you will find three new folders i.e.
```
Root
-> Objects
-> Types
-> Views
```

Now, select and expand Objects, here you can add new Object. Right-click or click on the red icon to add new Nodes. 

You will see the following interface.


![Modeler Interface](https://github.com/shoaib333/OPC-UA/blob/master/Images/1.jpg)


You can give the name "Boiler" (any name you like) to the parent object. Here you can also select to either go with AutoNodeIds or give the node id by yourself.


![Boiler Model](https://github.com/shoaib333/OPC-UA/blob/master/Images/2.jpg)


Assigning Node Ids by User:


![Manual Node Ids](https://github.com/shoaib333/OPC-UA/blob/master/Images/3.jpg)


Similarly, you can follow the same steps for the variable Pressure and Temperature. I am choosing Double for one variable and Float for the other just for the example case.


![Variable](https://github.com/shoaib333/OPC-UA/blob/master/Images/4.jpg)


There are many variable types available in OPC-UA and you can choose according to your needs. After adding variables, our simplest model of the boiler is complete.


![Available Data Types](https://github.com/shoaib333/OPC-UA/blob/master/Images/5.jpg)


Now, let's take a look at what options are available for these variable. Select an Object or Variable you want to see e.g. for Variable "Pressure" you can see AccessLevel, BrowseName, Description and UserAcceesLevel are some of them. 


![Attributes Editor](https://github.com/shoaib333/OPC-UA/blob/master/Images/6.jpg)


For our final step of Modelling, export this file into XML (save this project). 


![Save Model](https://github.com/shoaib333/OPC-UA/blob/master/Images/7.jpg)


Finally, we have the following XML file that has OPC-UA modelled Boiler Object.

```
<?xml version='1.0' encoding='utf-8'?>
<UANodeSet xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
           xmlns:uax="http://opcfoundation.org/UA/2008/02/Types.xsd"
           xmlns="http://opcfoundation.org/UA/2011/03/UANodeSet.xsd"
           xmlns:s1="http://yourorganisation.org/example_nodeset/"
           xmlns:xsd="http://www.w3.org/2001/XMLSchema">
    <NamespaceUris>
        <Uri>http://yourorganisation.org/example_nodeset/</Uri>
    </NamespaceUris>
  <Aliases>
    <Alias Alias="Float">i=10</Alias>
    <Alias Alias="Double">i=11</Alias>
    <Alias Alias="Organizes">i=35</Alias>
    <Alias Alias="HasTypeDefinition">i=40</Alias>
    <Alias Alias="HasComponent">i=47</Alias>
  </Aliases>
  <UAObject NodeId="i=1001" BrowseName="0:Boiler" ParentNodeId="i=85">
    <DisplayName>Boiler</DisplayName>
    <Description>The base type for all object nodes.</Description>
    <References>
      <Reference ReferenceType="Organizes" IsForward="false">i=85</Reference>
      <Reference ReferenceType="HasTypeDefinition">i=58</Reference>
      <Reference ReferenceType="HasComponent">i=1002</Reference>
      <Reference ReferenceType="HasComponent">i=1003</Reference>
    </References>
  </UAObject>
  <UAVariable NodeId="i=1002" BrowseName="0:Temperature" ParentNodeId="i=1001" DataType="Float">
    <DisplayName>Temperature</DisplayName>
    <Description>Temperature</Description>
    <References>
      <Reference ReferenceType="HasComponent" IsForward="false">i=1001</Reference>
      <Reference ReferenceType="HasTypeDefinition">i=63</Reference>
    </References>
    <Value>
      <uax:Float>0.0</uax:Float>
    </Value>
  </UAVariable>
  <UAVariable NodeId="i=1003" BrowseName="0:Pressure" ParentNodeId="i=1001" DataType="Double">
    <DisplayName>Pressure</DisplayName>
    <Description>Pressure</Description>
    <References>
      <Reference ReferenceType="HasComponent" IsForward="false">i=1001</Reference>
      <Reference ReferenceType="HasTypeDefinition">i=63</Reference>
    </References>
    <Value>
      <uax:Double>0.0</uax:Double>
    </Value>
  </UAVariable>
</UANodeSet>
```
Congratulation! we have successfully created our first OPC-UA Model.

## 2- Generating OPC-UA compatible C Source Code of the Physical Model
There are many OPC-UA compliant implementations available in different programming languages and platforms. For this example, I am going to use open-source implementation of OPC-UA called [Open62541](https://open62541.org/) in C language.

In order to have our Boiler physical process at the server, we can either manually define it or use the nodeset-compiler tool available in Open62641 and generate this code automatically from the XML we generated from the last step. Following are the steps to generate .c & .h structures from XML.

The first step is to get the open62541 source code at your system. So, clone the open62541 Github source code at your system. By default, the nodeset-compiler tool does not sync, so we need to also clone the sub-modules in this directory. Next, we will get all the subdirectories [2]. Place your XML from the last step to the ../open62541/tools/nodeset_compiler/ .

```
> git clone https://github.com/open62541/open62541.git
> cd open62541
> git submodule update --init --recursive
> cd /tools/nodeset_compiler
> python ./nodeset_compiler.py --types-array=UA_TYPES --existing ../../deps/ua-nodeset/Schema/Opc.Ua.NodeSet2.xml --xml Boiler.xml Boiler
>
INFO:__main__:Preprocessing (existing) ../../deps/ua-nodeset/Schema/Opc.Ua.NodeSet2.xml
INFO:__main__:Preprocessing Boiler.xml
INFO:__main__:Generating Code for Backend: open62541
INFO:__main__:NodeSet generation code successfully printed
>
```

After the previous code generation step, two files will be generated Boiler.h and Boiler.c. These files contain the Object definition of Boiler. In the next step, we will add these files to the Server address-space so that client can connect to the server and read/modify these parameters.

Following is the Boiler.h file. Please note that if you are doing any manual changes in the following files and later you decide to update your model. All of your changes will be lost.

```
/* WARNING: This is a generated file.
 * Any manual changes will be overwritten. */

#ifndef BOILER_H_
#define BOILER_H_


#ifdef UA_ENABLE_AMALGAMATION
# include "open62541.h"
#else
# include <open62541/server.h>
#endif



_UA_BEGIN_DECLS

extern UA_StatusCode Boiler(UA_Server *server);

_UA_END_DECLS

#endif /* BOILER_H_ */
```

In the following Boiler.c file, a Boiler object is created with NodeId 1001 as defined in the XML model. Later, two variables are added namely Pressure and Temperature. This is an automatically generated file so you should avoid doing any changes in this file.

```
/* WARNING: This is a generated file.
 * Any manual changes will be overwritten. */

#include "Boiler.h"


/* Boiler - ns=0;i=1001 */

static UA_StatusCode function_Boiler_0_begin(UA_Server *server, UA_UInt16* ns) {
UA_StatusCode retVal = UA_STATUSCODE_GOOD;
UA_ObjectAttributes attr = UA_ObjectAttributes_default;
attr.displayName = UA_LOCALIZEDTEXT("", "Boiler");
#ifdef UA_ENABLE_NODESET_COMPILER_DESCRIPTIONS
attr.description = UA_LOCALIZEDTEXT("", "The base type for all object nodes.");
#endif
retVal |= UA_Server_addNode_begin(server, UA_NODECLASS_OBJECT,
UA_NODEID_NUMERIC(ns[0], 1001),
UA_NODEID_NUMERIC(ns[0], 85),
UA_NODEID_NUMERIC(ns[0], 35),
UA_QUALIFIEDNAME(ns[0], "Boiler"),
UA_NODEID_NUMERIC(ns[0], 58),
(const UA_NodeAttributes*)&attr, &UA_TYPES[UA_TYPES_OBJECTATTRIBUTES],NULL, NULL);
return retVal;
}

static UA_StatusCode function_Boiler_0_finish(UA_Server *server, UA_UInt16* ns) {
return UA_Server_addNode_finish(server,
UA_NODEID_NUMERIC(ns[0], 1001)
);
}

/* Temperature - ns=0;i=1002 */

static UA_StatusCode function_Boiler_1_begin(UA_Server *server, UA_UInt16* ns) {
UA_StatusCode retVal = UA_STATUSCODE_GOOD;
UA_VariableAttributes attr = UA_VariableAttributes_default;
attr.minimumSamplingInterval = 0.000000;
attr.userAccessLevel = 1;
attr.accessLevel = 1;
/* Value rank inherited */
attr.valueRank = -1;
attr.dataType = UA_NODEID_NUMERIC(ns[0], 10);
UA_Float *variablenode_ns_0_i_1002_variant_DataContents =  UA_Float_new();
if (!variablenode_ns_0_i_1002_variant_DataContents) return UA_STATUSCODE_BADOUTOFMEMORY;
UA_Float_init(variablenode_ns_0_i_1002_variant_DataContents);
*variablenode_ns_0_i_1002_variant_DataContents = (UA_Float) 0.0;
UA_Variant_setScalar(&attr.value, variablenode_ns_0_i_1002_variant_DataContents, &UA_TYPES[UA_TYPES_FLOAT]);
attr.displayName = UA_LOCALIZEDTEXT("", "Temperature");
#ifdef UA_ENABLE_NODESET_COMPILER_DESCRIPTIONS
attr.description = UA_LOCALIZEDTEXT("", "Temperature");
#endif
retVal |= UA_Server_addNode_begin(server, UA_NODECLASS_VARIABLE,
UA_NODEID_NUMERIC(ns[0], 1002),
UA_NODEID_NUMERIC(ns[0], 1001),
UA_NODEID_NUMERIC(ns[0], 47),
UA_QUALIFIEDNAME(ns[0], "Temperature"),
UA_NODEID_NUMERIC(ns[0], 63),
(const UA_NodeAttributes*)&attr, &UA_TYPES[UA_TYPES_VARIABLEATTRIBUTES],NULL, NULL);
UA_Float_delete(variablenode_ns_0_i_1002_variant_DataContents);
return retVal;
}

static UA_StatusCode function_Boiler_1_finish(UA_Server *server, UA_UInt16* ns) {
return UA_Server_addNode_finish(server,
UA_NODEID_NUMERIC(ns[0], 1002)
);
}

/* Pressure - ns=0;i=1003 */

static UA_StatusCode function_Boiler_2_begin(UA_Server *server, UA_UInt16* ns) {
UA_StatusCode retVal = UA_STATUSCODE_GOOD;
UA_VariableAttributes attr = UA_VariableAttributes_default;
attr.minimumSamplingInterval = 0.000000;
attr.userAccessLevel = 1;
attr.accessLevel = 1;
/* Value rank inherited */
attr.valueRank = -1;
attr.dataType = UA_NODEID_NUMERIC(ns[0], 11);
UA_Double *variablenode_ns_0_i_1003_variant_DataContents =  UA_Double_new();
if (!variablenode_ns_0_i_1003_variant_DataContents) return UA_STATUSCODE_BADOUTOFMEMORY;
UA_Double_init(variablenode_ns_0_i_1003_variant_DataContents);
*variablenode_ns_0_i_1003_variant_DataContents = (UA_Double) 0.0;
UA_Variant_setScalar(&attr.value, variablenode_ns_0_i_1003_variant_DataContents, &UA_TYPES[UA_TYPES_DOUBLE]);
attr.displayName = UA_LOCALIZEDTEXT("", "Pressure");
#ifdef UA_ENABLE_NODESET_COMPILER_DESCRIPTIONS
attr.description = UA_LOCALIZEDTEXT("", "Pressure");
#endif
retVal |= UA_Server_addNode_begin(server, UA_NODECLASS_VARIABLE,
UA_NODEID_NUMERIC(ns[0], 1003),
UA_NODEID_NUMERIC(ns[0], 1001),
UA_NODEID_NUMERIC(ns[0], 47),
UA_QUALIFIEDNAME(ns[0], "Pressure"),
UA_NODEID_NUMERIC(ns[0], 63),
(const UA_NodeAttributes*)&attr, &UA_TYPES[UA_TYPES_VARIABLEATTRIBUTES],NULL, NULL);
UA_Double_delete(variablenode_ns_0_i_1003_variant_DataContents);
return retVal;
}

static UA_StatusCode function_Boiler_2_finish(UA_Server *server, UA_UInt16* ns) {
return UA_Server_addNode_finish(server,
UA_NODEID_NUMERIC(ns[0], 1003)
);
}

UA_StatusCode Boiler(UA_Server *server) {
UA_StatusCode retVal = UA_STATUSCODE_GOOD;
/* Use namespace ids generated by the server */
UA_UInt16 ns[2];
ns[0] = UA_Server_addNamespace(server, "http://opcfoundation.org/UA/");
ns[1] = UA_Server_addNamespace(server, "http://yourorganisation.org/example_nodeset/");
bool dummy = (
!(retVal = function_Boiler_0_begin(server, ns)) &&
!(retVal = function_Boiler_1_begin(server, ns)) &&
!(retVal = function_Boiler_2_begin(server, ns)) &&
!(retVal = function_Boiler_2_finish(server, ns)) &&
!(retVal = function_Boiler_1_finish(server, ns)) &&
!(retVal = function_Boiler_0_finish(server, ns))
); (void)(dummy);
return retVal;
}
```

So far, we are done with code generation for the Boiler physical process.

## 3- Integrating the Model onto the OPC-UA Server
Now, we will integrate the Boiler object to our server address-space so that clients can connect to the server and interact with it.

There are many ways to build a simple server application using open62541 API. For example, using single file release and with the complete source code with different code settings.

**(LINUX)**
Let's first build the open62541 source code and see what are the available options.

```
> git clone https://github.com/open62541/open62541.git
> cd open62541
> mkdir build
> cd build
> cmake ..
> cmake-gui ..
```

After "cmake-gui .." command you will see the make a graphical interface with different available build options. This is the default options and you can decide about your build. More details regarding the build options are available at the
[Open62541 Documentation](https://open62541.org/doc/current/building.html). 


![cmake-gui interface](https://github.com/shoaib333/OPC-UA/blob/master/Images/8.png)


Now, to work with single file release for our application i.e. open62541.c, open62541.h and library file we need to enable the following flag "UA_ENABLE_AMALGAMATION". 
After enabling the flag, press "Configure" and "Generate" buttons. It should be able to successfully configure and generate the required files. Now it's time to build the source code with the selected build flags. Close the window and go back to the command prompt.


![single file release option](https://github.com/shoaib333/OPC-UA/blob/master/Images/9.png)


**Note:** For more advanced options check "Grouped" and "Advance" to see all available flags.

On the command prompt, build the code to get the single file release of open62541.

```
> make

Scanning dependencies of target open62541-generator-types
[  4%] Generating src_generated/open62541/types_generated.c, src_generated/open62541/types_generated.h, src_generated/open62541/types_generated_handling.h, src_generated/open62541/types_generated_encoding_binary.h
[  4%] Built target open62541-generator-types
Scanning dependencies of target open62541-generator-namespace
... ... ... ...
... ... ... ...

[ 60%] Built target open62541-amalgamation-sourceScanning dependencies of target open62541-code-generation
[ 60%] Built target open62541-code-generationScanning dependencies of target open62541-object
[ 65%] Building C object CMakeFiles/open62541-object.dir/open62541.c.o
[ 95%] Built target open62541-objectScanning dependencies of target open62541[100%] Linking C static library bin/libopen62541.a
[100%] Built target open62541
>
```

After this step, you will see open62541.c and open62541.h files in the build directory. Also, you will have libopen62541.a file in the bin folder. Now, its time to use these single release files and build our Boiler server application.

Following is an example code for our Boiler Server.

```
/* This work is licensed under a Creative Commons CCZero 1.0 Universal License.
 * See http://creativecommons.org/publicdomain/zero/1.0/ for more information. */

#include <signal.h>
#include <stdio.h>
#include "open62541.h"

/* Files Boiler.h and Boiler.c are created from Boiler.xml */
#include "Boiler.h"

UA_Boolean running = true;

static void stopHandler(int sign)
{
    UA_LOG_INFO(UA_Log_Stdout, UA_LOGCATEGORY_SERVER, "received ctrl-c");
    running = false;
}

int main(int argc, char **argv)
{
    signal(SIGINT, stopHandler);
    signal(SIGTERM, stopHandler);

    UA_Server *server = UA_Server_new();
    UA_ServerConfig_setDefault(UA_Server_getConfig(server));

    UA_StatusCode retval;

    /* create nodes from nodeset */
    if (Boiler(server) != UA_STATUSCODE_GOOD)
    {
        UA_LOG_ERROR(UA_Log_Stdout, UA_LOGCATEGORY_SERVER, "Could not add the example nodeset. ");
        retval = UA_STATUSCODE_BADUNEXPECTEDERROR;
    } else {

        retval = UA_Server_run(server, &running);
    }

    UA_Server_delete(server);

    return (int) retval;
}
```

The above example is created using open62541 API. Here, we are adding the Boiler.h file that contains our C model. Finally, a function call to the Boiler with the server object will add Boiler object to the default Server address-space i.e. "Boiler(server)". Save this as a file name "server.c".

Finally, let's build this example using the following build and run commands.

```
> gcc Boiler.c open62541.c server.c -DUA_ENABLE_AMALGAMATION=true -o boiler
> ./boiler


[2019-11-26 14:14:02.518 (UTC+0100)] warn/server    Username/Password configured, but no encrypting SecurityPolicy. This can leak credentials on the network.
[2019-11-26 14:14:02.518 (UTC+0100)] warn/userland    AcceptAll Certificate Verification. Any remote certificate will be accepted.
[2019-11-26 14:14:02.520 (UTC+0100)] info/network    TCP network layer listening on opc.tcp://o780-258m:4840/

>
```

We have completed our Boiler Server example code. The server is now up and running and clients can connect to it and explore the address space.

## 4- Simple Client Application to explore Server Address-Space
Following is a simple client example that connects to server and brows object on the server Address-space.


```
/* This work is licensed under a Creative Commons CCZero 1.0 Universal License.
 * See http://creativecommons.org/publicdomain/zero/1.0/ for more information. */

#include <stdlib.h>
#include "open62541.h"

/*For exploring Boiler Node Object*/
#define BOILER_OBJECT_NODEID 1001

void browsobject(UA_BrowseResponse bResp)
{
    for(size_t i = 0; i < bResp.resultsSize; ++i)
    {
        for(size_t j = 0; j < bResp.results[i].referencesSize; ++j)
        {
            UA_ReferenceDescription *ref = &(bResp.results[i].references[j]);
            if(ref->nodeId.nodeId.identifierType == UA_NODEIDTYPE_NUMERIC)
            {
                printf("%-9d %-16d %-16.*s %-16.*s\n", ref->nodeId.nodeId.namespaceIndex,
                       ref->nodeId.nodeId.identifier.numeric, (int)ref->browseName.name.length,
                       ref->browseName.name.data, (int)ref->displayName.text.length,
                       ref->displayName.text.data);
            }
            else if(ref->nodeId.nodeId.identifierType == UA_NODEIDTYPE_STRING)
            {
                printf("%-9d %-16.*s %-16.*s %-16.*s\n", ref->nodeId.nodeId.namespaceIndex,
                       (int)ref->nodeId.nodeId.identifier.string.length,
                       ref->nodeId.nodeId.identifier.string.data,
                       (int)ref->browseName.name.length, ref->browseName.name.data,
                       (int)ref->displayName.text.length, ref->displayName.text.data);
            }
            /* TODO: distinguish further types */
        }
    }
}

int main(int argc, char *argv[])
{
    UA_Client *client = UA_Client_new();
    UA_ClientConfig_setDefault(UA_Client_getConfig(client));

    /* Listing endpoints */
    UA_EndpointDescription* endpointArray = NULL;
    size_t endpointArraySize = 0;
    UA_StatusCode retval = UA_Client_getEndpoints(client, "opc.tcp://localhost:4840", &endpointArraySize, &endpointArray);
    if(retval != UA_STATUSCODE_GOOD)
    {
        UA_Array_delete(endpointArray, endpointArraySize, &UA_TYPES[UA_TYPES_ENDPOINTDESCRIPTION]);
        UA_Client_delete(client);
        return EXIT_FAILURE;
    }

    printf("%i endpoints found\n", (int)endpointArraySize);
    for(size_t i=0;i<endpointArraySize;i++)
    {
        printf("URL of endpoint %i is %.*s\n", (int)i,
               (int)endpointArray[i].endpointUrl.length,
               endpointArray[i].endpointUrl.data);
    }
    UA_Array_delete(endpointArray,endpointArraySize, &UA_TYPES[UA_TYPES_ENDPOINTDESCRIPTION]);

    /* Connect to a server */
    retval = UA_Client_connect(client, "opc.tcp://localhost:4840");
    if(retval != UA_STATUSCODE_GOOD)
    {
        UA_Client_delete(client);
        return EXIT_FAILURE;
    }

    /* Browse some objects on the server*/
    printf("Browsing nodes in objects folder:\n");

    UA_BrowseRequest bReq;
    UA_BrowseRequest_init(&bReq);
    bReq.requestedMaxReferencesPerNode = 0;
    bReq.nodesToBrowse = UA_BrowseDescription_new();
    bReq.nodesToBrowseSize = 1;
    bReq.nodesToBrowse[0].nodeId = UA_NODEID_NUMERIC(0, UA_NS0ID_OBJECTSFOLDER); /* browse objects folder */
    bReq.nodesToBrowse[0].resultMask = UA_BROWSERESULTMASK_ALL; /* return everything */
    UA_BrowseResponse bResp = UA_Client_Service_browse(client, bReq);

    printf("%-9s %-16s %-16s %-16s\n", "NAMESPACE", "NODEID", "BROWSE NAME", "DISPLAY NAME");
    browsobject(bResp);

    bReq.nodesToBrowse[0].nodeId = UA_NODEID_NUMERIC(0, BOILER_OBJECT_NODEID); /* browse Boiler Object*/
    bResp = UA_Client_Service_browse(client, bReq);
    browsobject(bResp);

    UA_BrowseRequest_clear(&bReq);
    UA_BrowseResponse_clear(&bResp);

    UA_Client_disconnect(client);
    UA_Client_delete(client);

    return EXIT_SUCCESS;
}
```

Now, it's time to compile and execute the code to connect to the server and explore the address-space of the server. We should be able to see our added Boiler Object nodes.

```
> gcc open62541.c client.c -o client
> ./client


[2019-11-26 14:47:01.542 (UTC+0100)] warn/userland    AcceptAll Certificate Verification. Any remote certificate will be accepted.
[2019-11-26 14:47:01.542 (UTC+0100)] info/client    SecurityPolicy not specified -> use default #None
[2019-11-26 14:47:01.542 (UTC+0100)] warn/securitypolicy    Security policy None is used to create SecureChannel. Accepting all certificates
[2019-11-26 14:47:01.545 (UTC+0100)] info/client    TCP connection established
[2019-11-26 14:47:01.546 (UTC+0100)] info/client    Opened SecureChannel with SecurityPolicy http://opcfoundation.org/UA/SecurityPolicy#None
1 endpoints found
URL of endpoint 0 is opc.tcp://localhost:4840
[2019-11-26 14:47:01.546 (UTC+0100)] info/client    Connecting to endpoint opc.tcp://localhost:4840
[2019-11-26 14:47:01.546 (UTC+0100)] info/client    SecurityPolicy not specified -> use default #None
[2019-11-26 14:47:01.546 (UTC+0100)] warn/securitypolicy    Security policy None is used to create SecureChannel. Accepting all certificates
[2019-11-26 14:47:01.549 (UTC+0100)] info/client    TCP connection established
[2019-11-26 14:47:01.549 (UTC+0100)] info/client    Opened SecureChannel with SecurityPolicy http://opcfoundation.org/UA/SecurityPolicy#None
[2019-11-26 14:47:01.549 (UTC+0100)] info/client    Endpoint and UserTokenPolicy unconfigured, perform GetEndpoints
[2019-11-26 14:47:01.549 (UTC+0100)] info/client    Found 1 endpoints
[2019-11-26 14:47:01.549 (UTC+0100)] info/client    Endpoint 0 has 2 user token policies
[2019-11-26 14:47:01.549 (UTC+0100)] info/client    Selected Endpoint opc.tcp://localhost:4840 with SecurityMode None and SecurityPolicy http://opcfoundation.org/UA/SecurityPolicy#None
[2019-11-26 14:47:01.549 (UTC+0100)] info/client    Selected UserTokenPolicy open62541-anonymous-policy with UserTokenType Anonymous and SecurityPolicy http://opcfoundation.org/UA/SecurityPolicy#None
Browsing nodes in objects folder:
NAMESPACE NODEID           BROWSE NAME      DISPLAY NAME    
0         61               FolderType       FolderType      
0         2253             Server           Server          
0         1001             Boiler           Boiler          
0         58               BaseObjectType   BaseObjectType  
0         1002             Temperature      Temperature     
0         1003             Pressure         Pressure
```

Congratulation! You completed your first OPC-UA example using open62541 API and freeOPCUA modeller tool.

**Important Note: open62541 is an open-source implementation of OPC-UA and it is still in development and is constantly updated. This article is written on 26/11/2019. Later changes have to be incorporated regarding different function calls etc. However, I think the same steps can be followed to build OPC-UA application for faster prototyping.**

If you face any problems or have any question, you are more than welcome to contact me. Finally, suggestions, improvements and criticism are more than welcome as I am still learning more about it. Thanks for reading.

#OPCUA #open62541 #SoftwareModelling #FreeOpcUa #Industry4_0

**References**
1. [https://github.com/FreeOpcUa/opcua-modeler](https://github.com/FreeOpcUa/opcua-modeler)
2. [https://github.com/open62541/open62541/blob/master/doc/nodeset_compiler.rst](https://github.com/open62541/open62541/blob/master/doc/nodeset_compiler.rst)
3. [https://open62541.org](https://open62541.org)
4. [https://www.marketexpert24.com/wp-content/uploads/2019/09/industry-4.0.png](https://www.marketexpert24.com/wp-content/uploads/2019/09/industry-4.0.png)
5. [https://i.ytimg.com/vi/8DYN0oStKRI/maxresdefault.jpg](https://i.ytimg.com/vi/8DYN0oStKRI/maxresdefault.jpg)
6. [https://www.xplore-dna.net/pluginfile.php/7586/mod_page/content/5/OPCUA_01_Logo.png?time=1548235867115](https://www.xplore-dna.net/pluginfile.php/7586/mod_page/content/5/OPCUA_01_Logo.png?time=1548235867115)