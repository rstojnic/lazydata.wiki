This is the spec for the `~/.lazydata/config.yml` file version 1. 

## Version declaration

This property needs to be present

```yaml
version: 1
```

## Cloud credentials

Store the cloud credentials for the different providers. 

```yaml
credentials:
  - aws:
    - public_key: ABC...
    - private_key: ABC...
```

Currently only AWS credentials are supported, but others will be added soon. E.g. private key location for a specific host. 