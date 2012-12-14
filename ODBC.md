# JDBC Driver usage

# Introduction

The home page of the JDBC driver is: https://github.com/robfrank/orientdb-jdbc


# Download

# Installation

# Configuration

# Usage

Use your knowledge of JDBC API to work against OrientDB.
First get a connection
```java
    Properties info = new Properties();
    info.put("user", "admin");
    info.put("password", "admin");
    Connection conn = (OrientJdbcConnection) DriverManager.getConnection("jdbc:orient:remote:localhost/test", info);
```
Then execute a Statement and get the ResultSet
```java
    Statement stmt = conn.createStatement();
    
    ResultSet rs = stmt.executeQuery("SELECT stringKey, intKey, text, length, date FROM Item");
    
    rs.next();
    
    rs.getString("stringKey");
    rs.getInt("intKey");
    
    rs.close();
    stmt.close();
```

# Known limitations

# Future
