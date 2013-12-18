This is the main guide on using <b>OrientDB Enterprise Edition</b>. For more information look at [OrientDB Enterprise Edition](http://www.orientechnologies.com/enterprise.htm).

Enterprise Edition is in Beta stage, ask for a Trial by writing to: info@orientechnologies.com.

## Installation
The installation can be summarize in 2 steps:
- install the Agents
- install the Workbench Web Tool

### OrientDB Server agent
In order to enable Enterprise feature, copy the provided **agent-*.jar** file under the OrientDB Server "plugins" directory. The plugin will be hot loaded by the server after few seconds (look at the server's output). In case the plugin is not loaded restart the OrientDB Server.

_NOTE: Each OrientDB Server needs a separate Agent file with own activation code. You cannot install the same Agent into multiple OrientDB Server instances._

Once installed, the Agent Plugin displays the license information. Example:

    2013-12-18 16:52:43:206 INFO Installing dynamic plugin 'agent-39-0-1.6.2.jar'... [OServerPluginManager]
    
    ************************************************
    *       ORIENTDB  -  ENTERPRISE EDITION        *
    *                                              *
    * Copyrights (c) 2013 Orient Technologies LTD  *
    ************************************************
    * Version...: 1.6.2                            *
    * License...: 2P2tA1EO8oOoS/WkR2/023kdks922JDw *
    * Expires in: -25 days                         *
    ************************************************

## Install Workbench Application. 

