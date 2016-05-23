Once Cassandra has been installed (installation instructions can be found on the _Toolchain_ page), open the CQL console -

    cd $CASSANDRA_HOME/bin
    sh cqlsh

Enter the following commands -

    CREATE KEYSPACE radiotaxi WITH replication = {'class': 'SimpleStrategy', 'replication_factor': '1'}  AND durable_writes = true;

    CREATE TABLE radiotaxi.driver_info (
        username text PRIMARY KEY,
        balance int,
        car_no text,
        first_name text,
        last_name text,
        license_no text,
        mobile_no text,
        password text
    )
    
    CREATE TABLE radiotaxi.admin_list (
        username text PRIMARY KEY,
        first_name text,
        last_name text,
        password text
    )

    CREATE TABLE radiotaxi.rider_info (
        username text PRIMARY KEY,
        balance int,
        first_name text,
        last_name text,
        mobile_no text,
        password text
    )

    CREATE TABLE radiotaxi.unregistered_drivers (
        username text PRIMARY KEY,
        balance int,
        car_no text,
        first_name text,
        last_name text,
        license_no text,
        mobile_no text,
        password text
    )

    CREATE TABLE radiotaxi.matched_bookings (
        booking_id int PRIMARY KEY,
        dest_coord list<float>,
        destination text,
        driver text,
        fare int,
        orig_coord list<float>,
        origin text,
        rider text,
        time timestamp
    )

    CREATE TABLE radiotaxi.unmatched_bookings (
        booking_id int PRIMARY KEY,
        dest_coord list<float>,
        destination text,
        driver text,
        fare int,
        orig_coord list<float>,
        origin text,
        rider text,
        time timestamp
    )

