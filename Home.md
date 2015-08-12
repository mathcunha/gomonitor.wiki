# Welcome to the OwnCloud gomonitor wiki!
## General Config
### Step 1. Install sysstat
    sudo apt-get install sysstat
### Step 2. Install Logstash
    instructions can be found here https://www.elastic.co/downloads/logstash

## Apache Config
### Step 1. change access logging settings
    ...
    <VirtualHost *:80>
        LogFormat "%h %l %u %t \"%r\" %>s %b \"%{Referer}i\" \"%{User-agent}i\" %D" extended
        CustomLog ${APACHE_LOG_DIR}/access-extended.log extended
    </VirtualHost>

### Step 2. edit logstash conf file
	input {
	  file{
	   path => '/var/log/apache2/access-extended.log'
	   type => 'apache'
	   sincedb_path => '/usr/local/logstash/sincdb'
	  }

	  exec{
	   type => "server_metric"
	   command => "sar -S -r -u 1 3 | tail -8 | awk '{print $2, $3, $8}' | awk '{print}' ORS=',' | sed 's/%//g'"
	   interval => 5
	  }
	}
	filter {
	  if [type] == "apache"{
		grok {
		   match => ["message", "%{COMBINEDAPACHELOG} %{NUMBER:reqmsecs}"]
		}
		mutate {
			convert => [ "reqmsecs", "integer" ]
			convert => [ "bytes", "integer" ]
			convert => [ "response", "integer" ]
		}
		date {
			match => [ "timestamp", "dd/MMM/yyyy:HH:mm:ss Z" ]
		}
		grok{
		   match => ["request", "/%{USERNAME:servlet}/%{USERNAME:service}/%{GREEDYDATA:filepath}"]
		}
	  }

	  if [type] == "server_metric"{
		grok {
		  match => [ "message", "CPU user idle,all %{NUMBER:user} %{NUMBER:cpuidle},  ,kbmemfree kbmemused commit,%{NUMBER:kbmemfree} %{NUMBER:kbmemused} %{NUMBER:commit},  ,kbswpfree kbswpused ,%{NUMBER:kbswpfree} %{NUMBER:kbswpused} ," ]
		}
		mutate {
		  convert => [ "cpuidle", "float" ]
		  convert => [ "kbmemfree", "integer" ]
		  convert => [ "kbmemused", "integer" ]
		  convert => [ "kbswpfree", "integer" ]
		  convert => [ "kbswpused", "integer" ]
		}
		ruby {
		  code => "event['cpubusy'] = 100 - event['cpuidle'].to_f"
		}
	  }
	}
	output {
	  elasticsearch {
	    host => "ELASTICSEARCH_HOST"
	    port => "9200-9300"
	  }
	}

## MySQL Config
### Step 1. edit logstash conf file
	input {
		file {
			type => "mysql-slow"
			path => "/var/log/mysql/mysql-slow.log"
			codec => multiline {
				pattern => "^# User@Host:"
				negate => true
				what => previous
				}
		}
		exec{
			type => "server_metric"
			command => "sar -S -r -u 1 3 | tail -8 | awk '{print $2, $3, $8}' | awk '{print}' ORS=',' | sed 's/%//g'"
			interval => 5
		}
	}

	filter {
	  if [type] == "mysql-slow"{
			grok {
				match => [ "message", "^# User@Host: %{USER:user}(?:[[^]]+])?s+@s+%{HOST:host}?s+[%{IP:ip}?]" ]
			}
			grok {
				match => [ "message", "^# Query_time: %{NUMBER:duration:float}s+Lock_time: %{NUMBER:lock_wait:float} Rows_sent: %{NUMBER:results:int} s*Rows_examined: %{NUMBER:scanned:int}"]
			}
			grok {
				match => [ "message", "^SET timestamp=%{NUMBER:timestamp};" ]
			}
			date {
				match => [ "timestamp", "UNIX" ]
			}
			mutate {
				remove_field => "timestamp"
			}
		}
		if [type] == "server_metric"{
			grok {
				match => [ "message", "CPU user idle,all %{NUMBER:user} %{NUMBER:cpuidle},  ,kbmemfree kbmemused commit,%{NUMBER:kbmemfree} %{NUMBER:kbmemused} %{NUMBER:commit},  ,kbswpfree kbswpused ,%{NUMBER:kbswpfree} %{NUMBER:kbswpused} ," ]
			}
			mutate {
				convert => [ "cpuidle", "float" ]
				convert => [ "kbmemfree", "integer" ]
				convert => [ "kbmemused", "integer" ]
				convert => [ "kbswpfree", "integer" ]
				convert => [ "kbswpused", "integer" ]
			}
			ruby {
				code => "event['cpubusy'] = 100 - event['cpuidle'].to_f"
			}
		}
	}

	output {
	  elasticsearch {
	    host => "ELASTICSEARCH_HOST"
	    port => "9200-9300"
	  }
	}

source: https://www.phase2technology.com/blog/adding-mysql-slow-query-logs-to-logstash/