# Module rejson example

```java  
        Replicator r = new RedisReplicator("127.0.0.1", 6379, Configuration.defaultSetting());
        Modules.rejson(r);
        r.addCommandListener(new CommandListener() {
            @Override
            public void handle(Replicator replicator, Command command) {
                System.out.println(command);
            }
        });
        r.addRdbListener(new RdbListener.Adaptor() {
            @Override
            public void handle(Replicator replicator, KeyValuePair<?> kv) {
                if (!(kv instanceof KeyStringValueModule)) return;
                Module module = ((KeyStringValueModule) kv).getValue();
                if (!(module instanceof JsonModule)) return;
                JsonModule jsonModule = (JsonModule) module;
                System.out.println(jsonModule.getJson());
            }
        });
        r.open();
```