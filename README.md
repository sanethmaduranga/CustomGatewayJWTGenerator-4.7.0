# CustomGatewayJWTGenerator for WSO2 API Manager 4.7.0

A custom Gateway JWT Generator for WSO2 API Manager 4.7.0 that extends the default implementation to add additional claims to the backend JWT.

## Overview

This component extends `APIMgtGatewayJWTGeneratorImpl` and adds a `uuid` claim to the backend JWT passed to upstream services.

**Reference:** [Passing End-User Attributes to the Backend using JWT – WSO2 APIM 4.7.0](https://apim.docs.wso2.com/en/4.7.0/deploy-and-publish/deploy-on-gateway/api-gateway/passing-end-user-attributes-to-the-backend/passing-enduser-attributes-to-the-backend-using-jwt/)

## Build

Requires Java 11+ and Maven 3.6+.

```bash
mvn clean package
```

The JAR is generated at `target/CustomGatewayJWTGenerator-1.0-SNAPSHOT.jar`.

## Deployment

### 1. Copy the JAR to the dropins directory

```bash
cp target/CustomGatewayJWTGenerator-1.0-SNAPSHOT.jar \
  <APIM_HOME>/repository/components/dropins/
```

### 2. Configure deployment.toml

Add the following to `<APIM_HOME>/repository/conf/deployment.toml`:

```toml
[apim.jwt]
enable = true

[apim.jwt.gateway_generator]
impl = "org.wso2.carbon.test.CustomGatewayJWTGenerator"
```

### 3. Restart the server

```bash
sh <APIM_HOME>/bin/api-manager.sh restart
```

## Compatibility

| Component       | Version     |
|-----------------|-------------|
| WSO2 API Manager | 4.7.0       |
| carbon-apimgt   | 9.33.122    |
| Java            | 11 or later |
