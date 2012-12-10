# E-Mail plugin

Java class implementation:
    com.orientechnologies.orient.server.plugin.mail.OMailPlugin
Available since: **v. 1.2.0**.

# Introduction

Allows to send (and in future read) emails.

# Configuration

This plugin is configured as a [Server handler](DBServer#Handlers). The plugin can be configured in easy way by changing parameters:

<table>
  <tr><td>**Name**</td><td>**Description**</td><td>**Type**</td><td>**Example**</td><td>**Since**</td></tr>
  <tr><td>enabled</td><td>true to turn on, false (default) is turned off</td><td>boolean</td><td>true</td><td>1.2.0</td></tr>
  <tr><td>{{{profile.<name>.mail.smtp.host}}}</td><td>The SMTP host name or ip-address</td><td>string</td><td>smtp.gmail.com</td><td>1.2.0</td></tr>
  <tr><td>{{{profile.<name>.mail.smtp.port}}}</td><td>The SMTP port</td><td>number</td><td>587</td><td>1.2.0</td></tr>
  <tr><td>{{{profile.<name>.mail.smtp.auth}}}</td><td>Authenticate in SMTP</td><td>boolean</td><td>true</td><td>1.2.0</td></tr>
  <tr><td>{{{profile.<name>.mail.smtp.starttls.enable}}}</td><td>Enable the starttls</td><td>boolean</td><td>true</td><td>1.2.0</td></tr>
  <tr><td>{{{profile.<name>.mail.smtp.user}}}</td><td>The SMTP username</td><td>string</td><td>yoda@starwars.com</td><td>1.2.0</td></tr>
  <tr><td>{{{profile.<name>.mail.smtp.password}}}</td><td>The SMTP password</td><td>string</td><td>UseTh3F0rc3</td><td>1.2.0</td></tr>
  <tr><td>{{{profile.<name>.mail.date.format}}}</td><td>The date format to use, default is "yyyy-MM-dd HH:mm:ss"</td><td>string</td><td>yyyy-MM-dd HH:mm:ss</td><td>1.2.0</td></tr>
</table>

Default configuration in orientdb-server-config.xml. Example:
    <!-- MAIL, TO TURN ON SET THE 'ENABLED' PARAMETER TO 'true' -->
    <handler 
    class="com.orientechnologies.orient.server.plugin.mail.OMailPlugin">
      <parameters>
        <parameter name="enabled" value="true" />
        <!-- CREATE MULTIPLE PROFILES WITH profile.<name>... -->
        <parameter name="profile.default.mail.smtp.host" value="smtp.gmail.com"/>
        <parameter name="profile.default.mail.smtp.port" value="587" />
        <parameter name="profile.default.mail.smtp.auth" value="true" />
        <parameter name="profile.default.mail.smtp.starttls.enable" value="true" />
        <parameter name="profile.default.mail.smtp.user" value="test@gmail.com" />
        <parameter name="profile.default.mail.smtp.password" value="mypassword" />
        <parameter name="profile.default.mail.date.format" value="yyyy-MM-dd HH:mm:ss" />
      </parameters>
    </handler>

# Usage =

The message is managed as a map of properties containing all the fields those are part of the message.

Supported message's properties:
|| **Name** || **Description** || **Mandatory** || **Example** || **Since** ||
||to||destination addresses separated by commas||Yes||to : "first@mail.com", "second@mail.com"||1.2.0||
||cc||Carbon copy addresses separated by commas||No||cc: "first@mail.com", "second@mail.com"||1.2.0||
||bcc||Blind Carbon Copy addresses separated by commas||No||bcc : "first@mail.com", "second@mail.com"||1.2.0||
||subject||The subject of the message||No||subject : "This Email plugin rocks!"||1.2.0||
||message||The message's content||Yes||message : "Hi, how are you mate?"||1.2.0||
||date||The subject of the message. Pass a java.util.Date object or a string formatted following the rules specified in "mail.date.format" configuration parameter or "yyyy-MM-dd HH:mm:ss" is taken||No, if not specified current date is assumed||date : "2012-09-25 13:20:00"||1.2.0||
||attachments||The files to attach||No||attachments : ["tmp/2.eml"]("tmp/1.pdf",)||1.2.0||

# = From Server-Side Functions

The Email plugin install a new variable in the server-side function's context: "mail".

Example to send an email writing a function in JS:
    mail.send({
      to: "orientdb@ruletheworld.com",
      cc: "yoda@starwars.com",
      bcc: "darthvader@starwars.com",
      subject: "The EMail plugin works",
      message : "Sending email from OrientDB Server is so powerful to build real web applications!"
    });

# = From Java

    OMailPlugin plugin = OServerMain.server().getPlugin("mail");
    
    Map<String, Object> message = new HashMap<String, Object>();
    message.put("to",      "orientdb@ruletheworld.com");
    message.put("cc",      "yoda@starts.com");
    message.put("bcc",     "darthvader@starwars.com");
    message.put("subject", "The EMail plugin works");
    message.put("message", "Sending email from OrientDB Server is so powerful to build real web applications!");
    
    plugin.send(message);