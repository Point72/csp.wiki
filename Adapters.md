# Adapters


## Intro

To get various data sources into and out of the graph, various Input and
Output Adapters are available, such as CSV, Parquet, and database
adapters ( amongst others ).  Users can also write their own input and
output adapters, as explained below.

There are two types of Input Adapters: Historical ( aka Simulated )
adapters and Realtime Adapters.  Historical adapters are used to feed in
historical timeseries data into the graph from some data source which
has timeseries data.  Realtime Adapters are used to feed in live event
based data in realtime, generally events created from external sources
on separate threads.

There is not distinction of Historical vs Realtime output adapters since
outputs need not care if the generated timeseries data which are wired
into them are generated from realtime or historical inputs.

In CSP terminology, a single adapter corresponds to a single timeseries
edge in the graph.  There are common cases where a single data source
may be used to provide data to multiple adapter ( timeseries )
instances, for example a single CSV file with price data for many stocks
can be read once but used to provide data to many individual adapters,
one per stock.  In such cases an AdapterManager is used to coordinate
management of the single source ( CSV file, database, Kafka
connection, etc ) and provided data to individual adapters.

Note that adapters can be quickly written and prototyped in python, and
if needed can be moved to a c+ implementation for more efficiency.

## Kafka

The Kafka adapter is a user adapter to stream data from a Kafka bus as a
reactive time series. It leverages `librdkafka` internally. 

The `KafkaAdapterManager` instance represents a single connection to a
broker. A single connection can subscribe and/or publish to multiple
topics.

### API

```python
KafkaAdapterManager( broker, start_offset : typing.Union[KafkaStartOffset,timedelta,datetime] = None, 
                     group_id : str = None, group_id_prefix : str = '', max_threads = 100, max_queue_size = 1000000,
                     auth = False, security_protocol = 'SASL_SSL', sasl_kerberos_keytab = '', sasl_kerberos_principal = '', ssl_ca_location = '', sasl_kerberos_service_name = 'kafka',
                     rd_kafka_conf_options = None, debug : bool = False, poll_timeout : timedelta = timedelta(seconds=1)):
```

-   **`broker`**: name of the Kafka broker, such
    as `<a href="protocol://hostport" rel="nofollow">host:port</a>`

-   **`start_offset`**: signify where to start the stream playback from
    (defaults to `KafkaStartOffset.LATEST`). Can be one of the
    `KafkaStartOffset` enum types or: 
    -   `datetime` - to replay from the given absolute time
    -   `timedelta` - this will be taken as an absolute offset from
        starttime to playback from

-   **`group_id`**:  if set, this adapter will behave as a consume-once
    consumer.  start_offset may not be set in this case since adapter
    will always replay from the last consumed offset.

-   **`group_id_prefix**: when not passing an explicit group_id, a prefix
    can be supplied that will be use to prefix the UUID generated for
    the group_id

-   **`max_threads`**: maximum number of threads to create for
    consumers. The topics are round-robin'd onto threads to balance the
    load. The adapter won't create more threads than topics.

-   **`max_queue_size`**: maximum size of the (internal to Kafka)
    message queue. If the queue is full, messages can be dropped, so the
    default is very large

  

### MessageMapper

In order to publish or subscribe, you need to define a MsgMapper. These
are the supported message types:

-   **`JSONTextMessageMapper( datetime_type = DateTimeType.UNKNOWN )`**
-   **`ProtoMessageMapper( datetime_type = DateTimeType.UNKNOWN )`**

You should choose the `DateTimeType` based on how you want (when
publishing) or expect (when subscribing) your datetimes to be
represented on the wire. The supported options are:

-   UINT64_NANOS
-   UINT64_MICROS
-   UINT64_MILLIS
-   UINT64_SECONDS

The enum is defined in csp/adapters/kafka.py. 

Note the `JSONTextMessageMapper` currently does not have support for
lists. To subscribe to json data with lists, simply
subscribe using the `RawTextMessageMapper` and process the text into json
(e.g. via json.loads).

### Subscribing and Publishing

Once you have an `KafkaAdapterManager` object and a `MsgMapper` object, you
can subscribe to topics using the following method:

```python
KafkaAdapterManager.subscribe(ts_type: type, msg_mapper: MsgMapper, topic : str, key = None, field_map : typing.Union[dict,str] = None, meta_field_map: dict = None, push_mode: csp.PushMode = csp.PushMode.LAST_VALUE, adjust_out_of_order_time: bool = False):
```

-   **`ts_type`**: the timeseries type you want to get the data on. This
    can be a `csp.Struct` or basic timeseries type
-   **`msg_mapper`**: the `MsgMapper` object discussed above
-   **`topic`**: the topic to subscribe to
-   **`key`**: The key to subscribe to.  If `None`, then this will subscribe
    to all messages on the topic.  Note that in this "wildcard" mode,
    all messages will tick as "live" as replay in engine time cannot be
    supported
-   **`field_map`**: dictionary of `{message_field: struct_field}` to define
    how the subscribed message gets mapped onto the struct
-   **`meta_field_map`**: to extract meta information from the kafka
    message, provide a meta_field_map dictionary of meta field info →
    struct field name to place it into.  The following meta fields are
    currently supported:
    -   **`"partition"`**: which partition the message came from
    -   **`"offset"`**: the kafka offset of the given message
    -   **`"live"`**: whether this message is "live" and not being
        replayed
    -   **`"timestamp"`**: timestamp of the kafka message
    -   **`"key"`**: key of the message
-   **`push_mode`**: `csp.PushMode` (LAST_VALUE, NON_COLLAPSING, BURST)
-   **`adjust_out_of_order_time`**: in some cases it has been seen that
    kafka can produce out of order messages, even for the same key. 
    This allows the adapter to be more laz and allow it through by
    forcing time to max( time, prev time )

  
Similarly, you can publish on topics using the following method:

```python
KafkaAdapterManager.publish(msg_mapper: MsgMapper, topic : str, key : str, x:ts['T'], field_map : typing.Union[dict,str] = None):
```

-   **`msg_mapper`**: same as above
-   **`topic`**: same as above 
-   **`key`**: key to publish to
-   **`x`**: the timeseries to publish
-   **`field_map`**: dictionary of {struct_field: message_field} to define
    how the struct gets mapped onto the published message. Note this
    dictionary is the opposite of the field_map in subscribe()

### Known Issues

If you are having issues, such as not getting any output or the
application simply locking up, start by ensuring that you are logging
the adapter's status() with a csp.print/log call and set debug=True. 
Then follow the known issues below.

-   Reason: `[thrd:sasl_ssl://prdqtkafka01-a.saccap.int:9093/bootstrap]:
    sasl_ssl://prdqtkafka01-a.saccap.int:9093/bootstrap: GSSAPI Error:
    Unspecified GSS failure.  Minor code may provide more information
    (No Kerberos credentials available (default cache:
    FILE:/tmp/krb5cc_15001)) )`
    - **Resolution**: Kafka uses kerberos tickets for authentication.  Need to set-up kerberos token first

-   `Message received on unknown topic: errcode: Broker: Group
    authorization failed error: FindCoordinator response error: Group
    authorization failed.`
    - **Resolution**: Kafka broker running on windows are case sensitive to
kerberos token. When creating Kerberos token with kinit, make sure to
use principal name with case sensitive user id.

-   `authentication: SASL handshake failed (start (-4)): SASL(-4): no
    mechanism available: No worthy mechs found (after 0ms in state
    AUTH_REQ)`
    - **Resolution**: cyrus-sasl-gssapi needs to be installed on the box for Kafka kerberos authentication

-   `Message error on topic "an-example-topic". errcode: Broker:
    Topic authorization failed error: Subscribed topic not available:
    an-example-topic: Broker: Topic authorization failed )`
    - **Resolution**: The user account does not have access to the topic
      


