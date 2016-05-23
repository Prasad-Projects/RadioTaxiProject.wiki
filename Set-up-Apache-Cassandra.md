Once Cassandra has been installed (installation instructions can be found on the _Toolchain_ page), navigate to the Cassandra bin directory -

    cd $CASSANDRA_HOME/bin    
    ./cassandra


Copy the `radiotaxi_schema.cql` file from the local repository to the bin directory.    

Start the Cassandra shell

    ./cqlsh

At the cqlsh prompt, import the skeleton database

    source 'radiotaxi_schema.cql'

You can explore the database, and exit by typing

    quit

You can now delete the `radiotaxi_schema.cql` file if the schema has been successfully imported.

To set up an admin account, run _cqlsh_ (`sh cqlsh`) and execute the following command -

    use radiotaxi;    
    INSERT INTO admin_list (username, first_name, last_name, password) VALUES ('admin', 'Admin', 'Admin', 'd033e22ae348aeb5660fc2140aec35850c4da997');

This will set up an admin account with username "admin" and password "admin" to authorise drivers.

Reference - [Import and export schema in cassandra](http://stackoverflow.com/questions/16440606/import-and-export-schema-in-cassandra)