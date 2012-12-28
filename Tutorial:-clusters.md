Previous : [[Tutorial: Classes]] - Next: [[Tutorial: Clusters]]

To see all the records in a class use the [browse class](Console-Command-Browse-Class):

    > browse class OUser

In this case we are enlisting all the users of the database (further deepen [OrientDB security system](Security)), but for now *OUser* is a class like any other. For each query the console always shows us the number of the records in the result set and the Record's ID.

    ---+---------+--------------------+--------------------+--------------------+--------------------
      #| RID     |name                |password            |status              |roles               
    ---+---------+--------------------+--------------------+--------------------+--------------------
      0|     #5:0|admin               |{SHA-256}8C6976E5B5410415BDE908BD4DEE15DFB167A9C873FC4BB8A81F6F2AB448A918|ACTIVE              |[1]                 
      1|     #5:1|reader              |{SHA-256}3D0941964AA3EBDCB00CCEF58B1BB399F9F898465E9886D5AEC7F31090A0FB30|ACTIVE              |[1]                 
      2|     #5:2|writer              |{SHA-256}B93006774CBDD4B299389A03AC3D88C3A76B460D538795BC12718011A909FBA5|ACTIVE              |[1]                 
    ---+---------+--------------------+--------------------+--------------------+--------------------

The first column is a number used as an identifier to display the record's detail. To show the first record in detail is necessary to use the [display record](Console-Command-Display-Record) command with the number of record, in this case 0 (the first one):

    orientdb> display record 0
    --------------------------------------------------
    ODocument - Class: OUser   id: #5:0   v.0
    --------------------------------------------------
                    name : admin               
                password : {SHA-256}8C6976E5B5410415BDE908BD4DEE15DFB167A9C873FC4BB8A81F6F2AB448A918
                  status : ACTIVE              
                   roles : [#4:0=#4:0]         


Previous : [[Tutorial: Classes]] - Next: [[Tutorial: Clusters]]
