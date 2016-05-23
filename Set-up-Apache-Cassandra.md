Once Cassandra has been installed (installation instructions can be found on the _Toolchain_ page), navigate to the cassandra bin directory -

    cd $CASSANDRA_HOME/bin

Copy the `radiotaxi_schema.cql` file to the bin directory. Now execute

    source 'radiotaxi_schema.cql'

You can now delete the `.cql` file if the schema has been successfully imported.