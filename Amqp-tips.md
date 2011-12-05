Some tips for shipping your logs back via AMPQ.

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