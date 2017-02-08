### Disabling Logging:  
In **neonion/settings/default.py** change the value of `USER_LOGGING_ENABLED` into `False` in order to prevent user logging. This action will remove the Kibana-button from Neonion homepage.

### Adjusting Kibana:
In **neonion/settings/default.py** change the value of `KIBANA_URL` from `'http://127.0.0.1:5601'` into `'http://SERVER-ADDRESS:5601'`.

### Configuration to enable logging
```
input {
  file {
    start_position => "beginning"
    path => [ "/web/neonion.imp.fu-berlin.de/neonion-dev/logs/*.log" ] 
    type => "syslog"
    codec => multiline {
        pattern => "^%{TIMESTAMP_ISO8601} "
        negate => true
        what => "previous"
    }
  }
}

filter{

  grok {
  	match => [ "message", "%{TIMESTAMP_ISO8601:timestamp} %{GREEDYDATA:logmessage}"]
  }
  if [type] == "syslog" {
    grok {
        add_tag => [ "groked" ]
        match => ["message", ".*"]
        remove_tag => ["_grokparsefailure"]
    }
  }

  kv {
	 source => "logmessage"
	 field_split => ","
	 value_split => "="
  }
}

output {
  if[type]=="syslog"{
  	elasticsearch {
      hosts => "127.0.01:9200"
    } 	
    
  	stdout { codec => rubydebug}
  }
}
```