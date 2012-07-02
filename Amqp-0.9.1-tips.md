Some tips for shipping your logs back via AMQP 0.9.1.

## Setting up SSL

Follow the directions for rabbitMQ at http://www.rabbitmq.com/ssl.html

Then add 

    output {
    # Ship events to the amqp fanout queue named 'rawlogs"
      amqp {
        host => "your-rabbitmq-server"
        exchange_type => "fanout"
        name => "rawlogs"
        ssl  => true
        port => 5671
       }
    }

Note: The above does not verify the ssl Cert. To do this I think you need to add the public key of your CA to the keystore for java then turn on the 'verify_ssl' setting in the above config. I will post more when I can confirm that it works.

# Using a topic exchange and metadata for great justice
We leverage a topic exchange to allow users to live-tail logs based on various metadata in the logs

```
output {
  elasticsearch { cluster => 'logstash' host => 'es-server' port => 9300}
  amqp {
  	host => '127.0.0.1'
	durable => false
	exchange_type => 'topic'
	persistent => false
	key => "%{facility}.%{host}"
  }
}
```
In this case, our primary storage is ElasticSearch. However, we have a CLI application where users can "tail" the log stream. Since AMQP is not our primary transport, we set `durable` and `persistent` to false.

There is a Ruby based script that looks related posted as a Gist.
[Ruby CLI Gist](https://gist.github.com/1388077/3a574c9db93571adf734bac00e7be6073d200dcd)