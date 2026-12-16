---
title: NVUE API
author: NVIDIA
weight: 125
toc: 3
---
<style>
  .scroll{
    height: 500px;
    overflow-y: auto;
  }
</style>
{{%notice warning%}}
When you upgrade to Cumulus Linux 5.6 or later, the switch overwrites any manual configuration you performed by editing files in Cumulus Linux 5.5 or earlier, such as configuring the listening address, port, TLS, or certificate.
{{%/notice%}}

In addition to the CLI, NVUE supports a REST API. Instead of accessing Cumulus Linux using SSH, you can interact with the switch using an HTTP client, such as cURL or a web browser.

The `nvued` service provides access to the NVUE REST API. Cumulus Linux exposes the HTTP endpoint internally, which makes the NVUE REST API accessible locally within the Cumulus Linux switch. The NVUE CLI also communicates with the `nvued` service using internal APIs. To provide external access to the NVUE REST API, Cumulus Linux uses an HTTP reverse proxy server, and supports HTTPS and TLS connections from external REST API clients.

The following illustration shows the NVUE REST API architecture and illustrates how Cumulus Linux forwards the requests internally.

{{< img src = "/images/cumulus-linux/nvue-api-arch.png" >}}

## Supported HTTP Methods

The NVUE REST API supports the following methods:
- The **GET** method displays configuration and operational data, and is equivalent to the `nv show` commands.
- The **POST** method creates and submits operations. You typically use this method for `nv action` commands and for the `nv config` command to create revisions.
- The **PATCH** method replaces or unsets a configuration. You use this method for the `nv set` and `nv config apply` commands. You can either perform:
  - A *targeted* configuration patch to make a configuration change, where you run a specific NVUE REST API targeted at a particular OpenAPI end-point URI. Based on the NVUE schema definition, you need to direct the PATCH REST API request at a particular endpoint (for example, `/nvue_v1/vrf/<vrf-id>/router/bgp`) and provide the payload that conforms to the schema. With a targeted configuration patch, you can control individual resources.
  - A *root* patch, where you run the NVUE PATCH API on the root node of the schema so that a single PATCH operation can change one, some, or the entire configuration in a single payload. The payload of the PATCH method must be aware of the entire NVUE object model schema because you make the configuration changes relative to the root node `/nvue_v1`. You typically perform a *root patch* to push all configurations to the switch in bulk; for example, if you use an SDN controller or a network management system to push the entire switch configuration every time you need to make a change, regardless of how small or large. A root patch can also make configuration changes with fewer round trips to the switch.
  - The input payload in a PATCH request can have either a `set` or `unset` json object for the same resource, but not both. The order in which the API executes the `set` and `unset` objects is not deterministic and not supported.  
- The **DELETE** method deletes a configuration and is equivalent to the `nv unset` commands.

{{%notice note%}}
In Cumulus Linux 5.9 and earlier, the REST API PATCH response returns the full state of the NVUE system (your configuration change and all other NVUE configuration on the switch), which can be inefficient with large scale configurations as the system state grows with the configuration. In Cumulus Linux 5.10 and later, the REST API PATCH response returns only the resulting configuration change. The response typically equals the request payload; however, in certain instances the response returns additional changes that the NVUE server patches in automatically. For example, when using well-named interface names like swp1, NVUE configures the `type` automatically:

```
PATCH request: {'interface': {'swp1': {}}
PATCH Response: {'interface': {'swp1': {'type': 'swp'}},
...
```
{{%/notice%}}

{{%notice note%}}
In Cumulus Linux 5.10 and later, DELETE responses return a `204(No Content)` status code. In Cumulus Linux 5.9 and earlier, DELETE responses return `200` with an empty json body `({}`).
{{%/notice%}}

## Secure the API

The NVUE REST API supports HTTP basic authentication, and the same underlying authentication methods for username and password that the NVUE CLI supports. User accounts work the same on both the API and the CLI.

### Certificates
<!-- vale off -->
Cumulus Linux includes a self-signed certificate and private key to use on the server so that it works out of the box. The switch generates the self-signed certificate and private key when it boots for the first time. The X.509 certificate with the public key is in `/etc/ssl/certs/cumulus.pem` and the corresponding private key is in `/etc/ssl/private/cumulus.key`.
<!-- vale on -->
NVIDIA recommends you use your own certificates and keys. For the steps to generate self-signed certificates and keys, refer to the {{<exlink url="https://help.ubuntu.com/lts/serverguide/certificates-and-security.html" text="Ubuntu Certificates and Security documentation">}}.

Cumulus Linux lets you manage CA certificates (such as DigiCert or Verisign) and entity (end-point) certificates. Both a CA certificate and an entity certificate can contain a chain of certificates.

You can import certificates onto the switch (fetch certificates from an external source), set which certificate you want to use for the NVUE REST API, and show information about a certificate, such as the serial number, and the date and time during which the certificate is valid.

#### Import a Certificate

{{%notice note%}}
- You can import a maximum of 25 entity certificates and a maximum of 25 CA bundles. Each CA bundle file supports up to 100 CA certificates.
- The certificate you import contains sensitive private key information. NVIDIA recommends that you use a secure transport such as SFTP, SCP, or HTTPS.
{{%/notice%}}

- To import a CA certificate bundle file, run an `nv action import system security ca-certificate <cert-id>` command. A CA certificate bundle must be in .PFX or .P12 format.
- To import an entity certificate, run an `nv action import system security certificate <cert-id>`command. If the entity certificate is passphrase protected, you need to include the passphrase.

You must provide a certificate ID (`<cert-id>`) to uniquely identify the certificate you import.

The following example imports a CA certificate bundle with a public key and calls the certificate `tls-cert-1`. The public key is a Base64 ASCII encoded PEM string.

{{%notice note%}}
- You must enclose the public key in the NVUE command with three double quotes (`"""<public-key>"""`).
- With the REST API, you must enclose the public key with one double quote (`"<public-key>"`).
{{%/notice%}}

```
cumulus@switch:~$ nv action import system security ca-certificate tls-cert-1 data """<public-key>""" 
```

The following example imports an entity certificate and calls the certificate `tls-cert-1`. The certificate is passphrase protected with `mypassphrase`.

```
cumulus@switch:~$ nv action import system security certificate tls-cert-1 passphrase mypassphrase uri-bundle scp://user@pass:1.2.3.4:/opt/certs/cert.p12 
```

The following example imports an entity certificate with the public key URI `scp://user@pass:1.2.3.4` and private key URI `scp://user@pass:1.2.3.4`, and calls the certificate `tls-cert-1`. The certificate is not passphrase protected.

```
cumulus@switch:~$ nv action import system security certificate tls-cert-1 uri-public-key scp://user@pass:1.2.3.4 uri-private-key scp://user@pass:1.2.3.4
```

#### Set the Certificate to Use

You can configure the NVUE REST API to use a specific certificate.

The following example configures the API to use the certificate or CA bundle named `tls-cert-1`:

```
cumulus@switch:~$ nv set system api certificate tls-cert-1
cumulus@switch:~$ nv config apply
```

The following example configures the API to use the self-signed certificate:

```
cumulus@switch:~$ nv set system api certificate self-signed
cumulus@switch:~$ nv config apply
```

To unset the certificate to use with the NVUE REST API:

```
cumulus@switch:~$ nv unset system api certificate tls-cert-1
```

To configure a certificate to use for mutual authentication with mTLS:

```
cumulus@switch:~$ nv set system api mtls ca-certificate tls-cert-1
```

#### Delete Certificates

- To delete an entity certificate and the key data stored on the switch, run the `nv action delete system security certificate <cert-id>` command.
- To delete a CA certificate and the key data stored on the switch, run the `nv action delete system security ca-certificate <cert-id>` command.

The following command deletes the certificate `tls-cert-1`:

```
cumulus@switch:~$ nv action delete system security certificate tls-cert-1 
```

#### Show Certificate Information

- To show all the entity certificates on the switch, run the `nv show system security certificate` command.
- To show all the CA certificates on the switch, run the `nv show system security ca-certificate` command.

The following example shows all the entity certificates on the switch:

```
cumulus@switch:~$ nv show system security certificate
```

- To show the applications that are using a specific entity certificate, run the `nv show system security certificate <cert-id> installed` command.
- To show the applications that are using a specific CA certificate, run the `nv show system security ca-certificate <cert-id> installed` command.

The following example shows the applications that are using a specific entity certificate.

```
cumulus@switch:~$ nv show system security certificate tls-cert-1 installed
```

- To show detailed information about a specific entity certificate, run the `nv show system security certificate <cert-id> dump` command.
- To show detailed information about a specific CA certificate, run the `nv show system security ca-certificate <cert-id> dump` command.

The following example shows detailed information about the CA certificate `tls-cert-1`:

```
cumulus@switch:~$ nv show system security ca-certificate tls-cert-1 dump
```

To show the public key type of each entity certificate, run the `nv show system security certificate` command. The `key-type` field shows `rsa`, `ecdsa-p256`, `ecdsa-p384`, `ecdsa-p521`, `ed25519`, `mldsa44`, `mldsa65`, `mldsa87`, or `other`.

### TLS Profiles

A TLS profile defines the TLS versions, cipher suites, key exchange groups, and signature algorithms that the switch negotiates with NVUE REST API clients. Use a TLS profile to require post-quantum cryptography (PQC) key exchange with ML-KEM, to require ML-DSA authentication, or to restrict the algorithms to a policy such as CNSA 2.0.

An attacker can record encrypted REST API traffic today and decrypt it later with a quantum computer. The REST API carries switch configuration and credentials, so PQC key exchange protects that traffic. Until you select a TLS profile, the REST API keeps the TLS settings of earlier releases.

During the TLS handshake, the client offers the parameters it supports and the switch selects from the parameters that the profile allows. A profile that allows only post-quantum algorithms prevents clients that do not support them from connecting.

{{%notice note%}}
- PQC key exchange and ML-DSA authentication work only with TLS 1.3. A TLS 1.2 connection always uses classical algorithms.
- A TLS profile applies to both TLS and mTLS connections.
- Other applications on the switch, such as gNMI, syslog, and TACACS+, do not use TLS profiles and keep their current TLS settings.
{{%/notice%}}

#### Built-in Profiles

Cumulus Linux provides the following built-in profiles. You cannot modify or delete them.

| Profile | Accepts | TLS Versions | Key Exchange Groups | Signature Algorithms | Self-signed Certificate |
| ------- | ------- | ------------ | ------------------- | -------------------- | ----------------------- |
| `hybrid` | Any client that can verify the REST API certificate. The switch prefers PQC hybrid key exchange and falls back to classical key exchange. | 1.2 and 1.3 | In order of preference: `X25519MLKEM768`, `SecP256r1MLKEM768`, `SecP384r1MLKEM1024`, `MLKEM768`, `MLKEM1024`, then three classical groups. | Not set (OpenSSL default) | RSA |
| `pure-pqc` | Pure post-quantum clients only. | 1.3 | `MLKEM1024`, `MLKEM768` | `mldsa87`, `mldsa65`, `mldsa44` | ML-DSA-87 |
| `cnsa2.0` | CNSA 2.0 clients: pure ML-KEM-1024, ML-DSA-87, and AES-256-GCM. | 1.3 | `MLKEM1024` | `mldsa87` | ML-DSA-87 |

The `pure-pqc` and `cnsa2.0` profiles never change. A release can update the `hybrid` profile and documents the change in the release notes.

<!-- REVIEW: the spec lists the three classical groups of the hybrid profile only as "3 classical" and the order of the two pure ML-KEM groups only by count. Confirm the exact order with nv show system security tls profile hybrid on a candidate build. Delete this comment before publishing. -->

#### Select a Profile for the REST API

To select a TLS profile for the REST API, run the `nv set system api tls-profile <profile-id>` command. The profile can be a built-in profile or a user-defined profile.

The following example selects the `pure-pqc` profile:

```
cumulus@switch:~$ nv set system api tls-profile pure-pqc
cumulus@switch:~$ nv config apply
```

{{%notice warning%}}
If you select the `pure-pqc` or `cnsa2.0` profile, `nv config apply` shows a warning and asks you to confirm. TLS 1.2 clients, classical-only clients, and clients that do not offer a pure ML-KEM group can no longer connect to the REST API. These clients include browsers and the default cURL, Python, and Go clients. Make sure that your REST API clients support the profile before you apply the change.
{{%/notice%}}

To return the REST API to the TLS settings of earlier releases, unset the profile:

```
cumulus@switch:~$ nv unset system api tls-profile
cumulus@switch:~$ nv config apply
```

When you select, change, or unset a profile, the switch reloads the REST API web server gracefully. Requests in progress complete, new connections use the new settings, and `nvued` does not restart.

#### Create a User-defined Profile

To create a profile, run the `nv set system security tls profile <profile-id>` command, then set the fields you want. You can create, modify, and delete user-defined profiles.

The profile name:
- Starts with a letter and contains only letters, numbers, underscores, and hyphens. The name is 1 to 64 characters.
- Cannot equal or start with `hybrid`, `pure-pqc`, or `cnsa`, in any letter case.

You can set the following fields:

| Field | Description |
| ----- | ----------- |
| `description` | A description of the profile, up to 255 characters. |
| `version min` | The earliest TLS version to allow: `tls1.2` or `tls1.3`. If you do not set a value, the profile uses `tls1.2`. |
| `version max` | The latest TLS version to allow: `tls1.2` or `tls1.3`. If you do not set a value, the profile uses the newest TLS version that Cumulus Linux supports, which is `tls1.3`. A later release can enable a newer TLS version for a profile that does not set this field. |
| `cipher-suites` | The cipher suites, in order of preference. |
| `supported-groups` | The key exchange groups, in order of preference. |
| `signature-algorithms` | The signature algorithms, in order of preference. |

You enter each list in order of preference, with at least one value and no repeated values. Setting a list replaces the whole list. If you unset a list, the profile uses the setting of earlier releases for that list: the TLS 1.2 cipher list and the OpenSSL default TLS 1.3 cipher suites for `cipher-suites`, and the OpenSSL default groups and signature algorithms for `supported-groups` and `signature-algorithms`.

{{%notice note%}}
- The default TLS 1.2 cipher list of earlier releases includes suites that the `hybrid` profile does not offer, such as static RSA key exchange and CBC suites. To use only the TLS 1.2 suites of the `hybrid` profile, set `cipher-suites`.
- You cannot delete a profile while the REST API uses it.
- If you modify a profile that the REST API uses, `nv config apply` lists the applications that apply the new settings.
{{%/notice%}}

The following example creates a profile that allows TLS 1.3 only with hybrid ML-KEM key exchange groups, and selects it for the REST API:

```
cumulus@switch:~$ nv set system security tls profile corp-pq description "REST API, TLS 1.3, hybrid ML-KEM groups"
cumulus@switch:~$ nv set system security tls profile corp-pq version min tls1.3
cumulus@switch:~$ nv set system security tls profile corp-pq supported-groups X25519MLKEM768 SecP384r1MLKEM1024
cumulus@switch:~$ nv set system api tls-profile corp-pq
cumulus@switch:~$ nv config apply
```

The following example creates a profile that uses classical key exchange only. Use a profile like this if a device in the path drops the larger post-quantum handshake messages. The client must also offer classical groups, because clients such as current browsers and OpenSSL 3.5 based clients send a post-quantum key share by default.

```
cumulus@switch:~$ nv set system security tls profile corp-classical description "Classical key exchange only"
cumulus@switch:~$ nv set system security tls profile corp-classical supported-groups x25519 secp256r1 secp384r1
cumulus@switch:~$ nv set system api tls-profile corp-classical
cumulus@switch:~$ nv config apply
```

To unset a field, run the `nv unset system security tls profile <profile-id> <field>` command. The field returns to the setting of earlier releases. To delete a profile, run the `nv unset system security tls profile <profile-id>` command.

<!-- REVIEW: the spec says nv unset of a field on a built-in profile "leaves it unchanged" in SW-10 but rejects a change to a built-in profile (V1). The draft says built-in profiles cannot be modified or deleted and does not describe unset. Confirm the behavior on a candidate build. Delete this comment before publishing. -->

##### Profile Values

The following table shows the cipher suites you can set in `cipher-suites`:

| Value | TLS Version |
| ----- | ----------- |
| `TLS_AES_256_GCM_SHA384` | 1.3 |
| `TLS_AES_128_GCM_SHA256` | 1.3 |
| `TLS_CHACHA20_POLY1305_SHA256` | 1.3 |
| `TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384` | 1.2 |
| `TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384` | 1.2 |
| `TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256` | 1.2 |
| `TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256` | 1.2 |
| `TLS_ECDHE_ECDSA_WITH_CHACHA20_POLY1305_SHA256` | 1.2 |
| `TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305_SHA256` | 1.2 |

The following table shows the key exchange groups you can set in `supported-groups`. TLS 1.2 key exchange uses only the classical ECDHE groups.

| Value | Class | Requires TLS 1.3 |
| ----- | ----- | ---------------- |
| `X25519MLKEM768` | PQC hybrid | Yes |
| `SecP256r1MLKEM768` | PQC hybrid | Yes |
| `SecP384r1MLKEM1024` | PQC hybrid | Yes |
| `MLKEM768` | Pure ML-KEM | Yes |
| `MLKEM1024` | Pure ML-KEM | Yes |
| `x25519`, `x448`, `secp256r1`, `secp384r1`, `secp521r1` | Classical ECDHE | No |
| `ffdhe2048`, `ffdhe3072`, `ffdhe4096` | Classical finite field | Yes |

The following table shows the signature algorithms you can set in `signature-algorithms`:

| Value | Family | TLS Version |
| ----- | ------ | ----------- |
| `mldsa44`, `mldsa65`, `mldsa87` | ML-DSA | 1.3 |
| `ecdsa_secp256r1_sha256`, `ecdsa_secp384r1_sha384`, `ecdsa_secp521r1_sha512` | ECDSA | 1.2 and 1.3 |
| `rsa_pss_rsae_sha256`, `rsa_pss_rsae_sha384`, `rsa_pss_rsae_sha512` | RSA-PSS | 1.2 and 1.3 |
| `rsa_pss_pss_sha256`, `rsa_pss_pss_sha384`, `rsa_pss_pss_sha512` | RSA-PSS (RSA-PSS key) | 1.2 and 1.3 |
| `rsa_pkcs1_sha256`, `rsa_pkcs1_sha384`, `rsa_pkcs1_sha512` | RSA PKCS#1 v1.5 | 1.2 only for handshake signatures |
| `ed25519`, `ed448` | EdDSA | 1.2 and 1.3 |

#### Certificates and TLS Profiles

The REST API presents one server certificate, which can be a classical or an ML-DSA certificate. The profile controls which certificate the REST API can use:

- If `system api certificate` is not set, the REST API presents the self-signed RSA certificate when the profile allows RSA signatures. Otherwise, the REST API presents a self-signed ML-DSA-87 certificate, which Cumulus Linux generates when needed.
- If you set `system api certificate`, the certificate key must be able to sign with one of the signature algorithms in the profile. If the profile lists only ML-DSA signature algorithms, such as `pure-pqc` and `cnsa2.0`, the certificate and any intermediate CA certificates must also use one of those algorithms for the key and the signature.
- With mTLS and a profile that lists only ML-DSA signature algorithms, the REST API accepts only ML-DSA client certificates. The CA certificates in `system api mtls ca-certificate` must use one of the profile algorithms for the key and the signature, the CRL in `system api mtls crl` must use one of them for the signature, and the switch does not use the system CA bundle.

You can import ML-DSA-44, ML-DSA-65, and ML-DSA-87 certificates, CA certificates, and CRLs with the `nv action import system security` commands. You cannot import them when FIPS mode is enabled.

<!-- REVIEW: the spec leaves FIPS mode behavior open (OI-1). The draft states only that ML-DSA import is not supported in FIPS mode (SW-21) and does not list which profiles are valid in FIPS mode. Confirm with the owner before publishing. Delete this comment before publishing. -->

The following example imports an ML-DSA certificate and a client CA, configures the REST API to use them with mTLS, and selects the `pure-pqc` profile:

```
cumulus@switch:~$ nv action import system security certificate api-mldsa uri-bundle scp://admin@10.1.1.100/certs/api-mldsa.p12 passphrase mypassphrase
cumulus@switch:~$ nv action import system security ca-certificate client-ca uri scp://admin@10.1.1.100/certs/client-ca-mldsa.pem
cumulus@switch:~$ nv set system api certificate api-mldsa
cumulus@switch:~$ nv set system api mtls ca-certificate client-ca
cumulus@switch:~$ nv set system api tls-profile pure-pqc
cumulus@switch:~$ nv config apply
```

<!-- REVIEW: the import command forms (uri-bundle with passphrase, and ca-certificate with uri) are adapted from the spec example. The page documents data and uri-bundle for CA and entity certificates; confirm the uri keyword for ca-certificate on a candidate build. Delete this comment before publishing. -->

To verify the connection from a client that has OpenSSL 3.5 and an ML-DSA client certificate, run the `openssl s_client` command. The following example uses port 8765, the default REST API port:

```
user@client:~$ openssl s_client -connect 192.0.2.10:8765 -groups MLKEM1024 -sigalgs mldsa87 -CAfile api-ca.pem -cert client.crt -key client.key </dev/null
```

The output shows `Negotiated TLS1.3 group: MLKEM1024` and `Peer signature type: mldsa87`.

#### Apply-time Checks

The `nv config apply` command rejects a TLS profile or a profile selection that cannot work, and the error names the profile and the reason. For example, `nv config apply` fails if:
- `version min` is later than `version max`.
- You set `cipher-suites`, `supported-groups`, or `signature-algorithms` and an enabled TLS version has no usable value in the list.
- The profile sets ML-KEM groups or ML-DSA signature algorithms and TLS 1.3 is not enabled.
- The profile enables TLS 1.2 and lists only ML-DSA signature algorithms.
- The certificate that the REST API presents cannot sign with the profile signature algorithms, or, with an ML-DSA-only profile, the mTLS CA certificates or CRL do not use an ML-DSA algorithm.
- The profile selected for the REST API does not exist, or you delete a profile that the REST API uses.

`nv config apply` shows a warning and asks you to confirm if:
- You select the `pure-pqc` or `cnsa2.0` profile.
- The profile enables TLS 1.2 and the REST API presents an ML-DSA certificate. TLS 1.2 clients cannot connect because ML-DSA works only with TLS 1.3.
- The profile includes cipher suites for a TLS version that is not enabled. The switch ignores these suites.
- mTLS is configured with a profile that does not list only ML-DSA algorithms, and no CA certificate can sign with a profile signature algorithm.

If a rendered web server configuration is not valid, `nv config apply` fails and the active configuration does not change.

#### Show TLS Profile Information

- To show all TLS profiles, run the `nv show system security tls profile` command.
- To show the settings of a profile, run the `nv show system security tls profile <profile-id>` command.
- To show the applications that use a profile, run the `nv show system security tls profile <profile-id> in-use-by` command. The only application is `nvue-rest-api`.
- To show the profile the REST API uses, run the `nv show system api` command.

<!-- TODO: capture `nv show system security tls profile` and `nv show system security tls profile <profile-id>` output on a switch and paste here -->

The NVUE REST API provides the same information at `/nvue_v1/system/security/tls/profile`.

<!-- vale off -->
### API-only User
<!-- vale on -->
To create an API-only user without SSH permissions, use Linux group permissions. You can create the API-only user in the ZTP script.

```
# Create the dedicated automation user 
adduser --disabled-password --gecos "Automation User,,,," --shell /usr/bin/nologin automation

# Set the password
echo 'automation:password!' | chpasswd

# Add the user to nvapply group to make NVUE config changes
adduser automation nvapply
```

### HTTP Response Compression

You can enable compression of HTTP responses for client requests with the Content-Encoding: gzip header to reduce data size and improve performance. When accessing the API over slow network connections or retrieving large datasets, response times can be significant.

HTTP response compression is disabled by default. To enable HTTP response compression, run the `nv set system api compression gzip` command:

```
cumulus@switch:~$ nv set system api compression gzip
cumulus@switch:~$ nv config apply
```

To disable HTTP response compression, run the `nv unset system api compression` command.

To show if HTTP response compression is enabled, run the `nv show system api` command. The command output shows `compression  enabled` when HTTP response compression is enabled.

```
cumulus@switch:~$ nv show system api
                     operational  applied    
-------------------  -----------  -----------
state                enabled      enabled    
compression          gzip         gzip       
port                 8765         8765       
certificate          self-signed  self-signed
token-expiration     60           60         
[listening-address]  any                     
connections                                  
  active             1                       
  accepted           1                       
  handled            1                       
  requests           1                       
  reading            0                       
  writing            1                       
  waiting            0  
```

### Control Plane ACLs

You can secure the API by configuring:
- A listening address; see {{<link url="#api-port-and-listening-address" text="API Port and Listening Address">}} below.
- Control plane ACLs; see the following example.

This example shows how to create ACLs to allow users from the management subnet and the local switch to communicate with the switch using REST APIs, and restrict all other access.

```
cumulus@switch:~$ nv set acl API-PROTECT type ipv4 
cumulus@switch:~$ nv set acl API-PROTECT rule 10 action permit
cumulus@switch:~$ nv set acl API-PROTECT rule 10 match ip .protocol tcp .dest-port 8765 .source-ip 192.168.200.0/24
cumulus@switch:~$ nv set acl API-PROTECT rule 10 remark "Allow the Management Subnet to talk to API"

cumulus@switch:~$ nv set acl API-PROTECT rule 20 action permit
cumulus@switch:~$ nv set acl API-PROTECT rule 20 match ip .protocol tcp .dest-port 8765 .source-ip 127.0.0.1
cumulus@switch:~$ nv set acl API-PROTECT rule 20 remark "Allow the local switch to talk to the API"

cumulus@switch:~$ nv set acl API-PROTECT rule 30 action deny
cumulus@switch:~$ nv set acl API-PROTECT rule 30 match ip .protocol tcp .dest-port 8765
cumulus@switch:~$ nv set acl API-PROTECT rule 30 remark "Block everyone else from talking to the API"

cumulus@switch:~$ nv set system control-plane acl API-PROTECT inbound
```

### JWT-based Authentication

The NVUE REST API supports <span class="a-tooltip">[JWT](## "JSON Web Token")</span>-based authentication, which is a compact way of representing claims in Json format. The server signs the claims and adds a digital signature (Message Authentication Code) to the token in a <span class="a-tooltip">[JWS](## "JSON Web Signature")</span> structure.

When you make an API request, you include the token in the authorization header so that the switch can verify that the token is valid.

#### Generate a Token

To generate a token, run the following cURL command:

```
cumulus@switch:~$ curl -k --user "cumulus:cumulus" --request GET 'https://127.0.0.1:8765/nvue_v1/api-token'
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJOVlVFLWN1bXVsdXMiLCJzdWIiOiJ1c2VyMSIsImF1ZCI6Ik5WVUUtQVBJLUNMSUVOVCIsImV4cCI6MTc0ODkwNDIyNy41NDY3MTcsImlhdCI6MTc0ODg5ODIyNy41NDY3MTcsImhhc2giOiJlOTI2YWU5NDhkN2VkMTI2ZDk3OTQyY2M5MGJjMmU3N2VhMDI5NTc2ZDk5YzgxMjEwYmZiMDNmZjdmODlmMTBiYWMzMzk0MjlhMjIzYjk4MDdmOWE1M2FjZGVmZDZmZjQ2MWNhODhkZDlhNmVhNzU1NWFiNjg0YTc5OWJmMDNjMSJ9.2vVTqg5oj3183vb50luKlgnETiFsXDkTdvrPor6KQSI"
}
```

To use the token in subsequent requests:

```
cumulus@switch:~$ curl -k -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJOVlVFLWN1bXVsdXMiLCJzdWIiOiJ1c2VyMSIsImF1ZCI6Ik5WVUUtQVBJLUNMSUVOVCIsImV4cCI6MTc0ODkwNDIyNy41NDY3MTcsImlhdCI6MTc0ODg5ODIyNy41NDY3MTcsImhhc2giOiJlOTI2YWU5NDhkN2VkMTI2ZDk3OTQyY2M5MGJjMmU3N2VhMDI5NTc2ZDk5YzgxMjEwYmZiMDNmZjdmODlmMTBiYWMzMzk0MjlhMjIzYjk4MDdmOWE1M2FjZGVmZDZmZjQ2MWNhODhkZDlhNmVhNzU1NWFiNjg0YTc5OWJmMDNjMSJ9.2vVTqg5oj3183vb50luKlgnETiFsXDkTdvrPor6KQSI" --request GET 'https://127.0.0.1:8765/nvue_v1/system/api?rev=applied'

Output:
 {
  "certificate": "server_cert",
  "listening-address": {},
  "port": 8765,
  "state": "enabled",
  "token-expiration": 100
}
```

When the switch issues a valid token, it continues to work until the expiration time unless:
- The token expiration time is 0.
- You make local account changes.
- The NVUE service restarts.
- You perform a system reboot (including warm reboot).

#### Token Expiration

To set the token expiration time, run the `nv set system api token-expiration <minutes>` command. You can set a value between 0 and 10080 minutes. The default value is 60 minutes. If set the expiration time to 0, Cumulus Linux does not issue a token and all previously issued tokens do not work.

{{< tabs "TabID258 ">}}
{{< tab "Curl Command ">}}

```
cumulus@switch:~$ curl -u 'cumulus:cumulus' -d '{"token-expiration": 10080}' -H 'Content-Type: application/json' -k -X PATCH https://127.0.0.1:8765/nvue_v1/system/api/?rev=2
{
 "token-expiration": 10080
}
```

{{< /tab >}}
{{< tab "NVUE CLI ">}}

The following example sets the expiration time to one week (24x7x60):

```
cumulus@switch:~$ nv set system api token-expiration 10080
cumulus@switch:~$ nv config apply
```

To unset the expiration, run the `nv unset system api token-expiration` command.

To show the configured token expiration time, run the `nv show api` command:

```
cumulus@switch:~$ nv show system api
                     operational  applied    
-------------------  -----------  -----------
state                enabled      enabled    
port                 8765         8765       
certificate          self-signed  self-signed
token-expiration     60           60         
[listening-address]  any                     
connections                                  
  active             1                       
  accepted           1                       
  handled            1                       
  requests           1                       
  reading            0                       
  writing            1                       
  waiting            0 
```

{{< /tab >}}
{{< /tabs >}}

To show the configured token expiration time, run the `nv show api` command:

```
cumulus@switch:~$ nv show system api
                     operational  applied    
-------------------  -----------  -----------
state                enabled      enabled    
port                 8765         8765       
certificate          self-signed  self-signed
token-expiration     60           60         
[listening-address]  any                     
connections                                  
  active             1                       
  accepted           1                       
  handled            1                       
  requests           1                       
  reading            0                       
  writing            1                       
  waiting            0 
```

## Supported Objects

The NVUE object model supports most features on the Cumulus Linux switch. The following list shows the supported objects. The NVUE API supports more objects within each of these objects. To see a full listing of the supported API endpoints, refer to the {{<exlink url="https://api-prod.nvidia.com/openapi-browser" text="NVUE API browser tool">}}.

| High-level Objects | Description |
| ------------------ | ----------- |
| acl | Access control lists. |
| bridge | Bridge domain configuration. |
| evpn | EVPN configuration. |
| interface | Interface configuration. |
| mlag | MLAG configuration. |
| nve | Network virtualization configuration, such as VXLAN-specific MLAG configuration and VXLAN flooding. |
| platform | Platform configuration, such as hardware and software components. |
| qos | QoS RoCE configuration. |
| router | Router configuration, such as router policies, global BGP and OSPF configuration, PBR, PIM, IGMP, VRR, and VRRP configuration. |
| service | DHCP relays and server, NTP, PTP, LLDP and syslog configuration. |
| system | Global system settings, such as the reserved routing table range for PBR and the reserved VLAN range for layer 3 VNIs, system login messages and switch reboot history. |
| vrf | VRF configuration. |

## Use the API

The NVUE CLI and the REST API are equivalent in functionality; you can run all management operations from the REST API or from the CLI. The NVUE object model drives both the REST API and the CLI management operations. All operations are consistent; for example, the CLI `nv show commands` reflect any PATCH operation (create and update) you run through the REST API.
<!-- vale off -->
NVUE follows a declarative model, removing context-specific commands and settings. The structure of NVUE is like a big tree that represents the entire state of a Cumulus Linux instance. At the base of the tree are high level branches representing objects, such as router and interface. Under each of these branches are more branches. As you navigate through the tree, you gain a more specific context. At the leaves of the tree are actual attributes, represented as key-value pairs. The path through the tree is similar to a filesystem path.
<!-- vale on -->

Cumulus Linux enables the NVUE REST API by default. To disable the NVUE REST API, run the `nv set system api state disabled` command.

{{%notice note%}}
To use the NVUE REST API in Cumulus Linux 5.6 and later, you must {{<link url="/User-Accounts" text="change the password for the cumulus user">}}; otherwise you see 403 responses when you run commands.
{{%/notice%}}

### API Port and Listening Address

This section shows how to:
- Set the NVUE REST API port. If you do not set a port, Cumulus Linux uses the default port 8765.
- Specify the NVUE REST API listening address; you can specify an IPv4 address, IPv6 address, or `localhost`. If you do not specify a listening address, NGINX listens on all addresses for the target port.

{{< tabs "TabID130 ">}}
{{< tab "NVUE Commands ">}}

The following example sets the port to 8888:

```
cumulus@switch:~$ nv set system api port 8888
cumulus@switch:~$ nv config apply
```

You can listen on multiple interfaces by specifying different listening addresses:

```
cumulus@switch:~$ nv set system api listening-address 10.10.10.1
cumulus@switch:~$ nv set system api listening-address 10.10.20.1
cumulus@switch:~$ nv config apply
```

The following example configures the listening address on eth0, which has IP address 172.0.24.0 and uses the management VRF by default:

```
cumulus@switch:~$ nv set system api listening-address 172.0.24.0
cumulus@switch:~$ nv config apply
```

The following example configures VRF BLUE on swp1, which has IP address 10.10.20.1, then sets the API listening address to the IP address for swp1 (configured for VRF BLUE).

```
cumulus@switch:~$ nv set interface swp1 ip address 10.10.10.1/24
cumulus@switch:~$ nv set interface swp1 vrf BLUE
cumulus@switch:~$ nv config apply

cumulus@switch:~$ nv set system api listening-address 10.10.10.1
cumulus@switch:~$ nv config apply
```

{{</ tab >}}
{{< tab "Curl Command ">}}

The following example sets the port to 8888:

```
cumulus@switch:~$ curl -u 'cumulus:cumulus' -k --request PATCH https://localhost:8765/nvue_v1/system/api?rev=2 -H 'Content-Type:application/json' -d '{"port": 8888 }'
```

You can listen on multiple interfaces by specifying different listening addresses. The following example sets localhost, interface address 10.10.10.1, and 10.10.20.1 as listen-addresses.

```
cumulus@switch:~$ curl -u 'cumulus:cumulus' -k --request PATCH https://localhost:8765/nvue_v1/system/api/listening-address?rev=2 -H 'Content-Type:application/json' -d '{ "localhost": {}, "10.10.10.1": {}, "10.10.20.1": {}}'
```

The following example configures the listening address on eth0, which has IP address 172.0.24.0 and uses the management VRF by default:

```
cumulus@switch:~$ curl -u 'cumulus:cumulus' -k --request PATCH https://localhost:8765/nvue_v1/system/api/listening-address?rev=2 -H 'Content-Type:application/json' -d '{"172.0.24.0": {}}'
```

{{< /tab >}}
{{< /tabs >}}

### Show NVUE REST API Information

To show REST API port configuration, state (enabled or disabled), certificate, listening address, and connection information:

{{< tabs "TabID270 ">}}
{{< tab "NVUE Commands ">}}

Run the `nv show system api` command:

```
cumulus@switch:~$ nv show system api
                  operational     applied
--------------    -----------     -------
port                 8888         8888     
state                enabled      enabled
certificate          self-signed  self-signed  
[listening-address]  localhost    localhost
connections
  accepted        31
  active          1
  handled         33
  reading         0
  requests        28
  waiting         0
  writing         1
```

To show connection information only, run the `nv show system api connections` command:

```
cumulus@switch:~$ nv show system api connections
          operational  applied
--------  -----------  -------
accepted  31                  
active    1                   
handled   33                  
reading   0                   
requests  28                   
waiting   0                   
writing   1     
```

To show the configured listening address, run the `nv show system api listening-address` command:

```
cumulus@switch:~$ nv show system api listening-address
---------
localhost
```

To show all the certificates installed on the switch, run the `nv show system security certificate` command. To show information about a specific certificate, such as the serial number and how long the certificate is valid, run the `nv show system security certificate <certificate>` command:

```
cumulus@switch:~$ nv show system security certificate tls-cert-1 
               operational                applied  pending 
-------------  -------------------------  -------  ------- 
installed      
 app           TLS 
serial-number  67:03:3B:B4:6E:35:D3 
valid-from     2023-02-14T00:35:18+00:00 
valid-to       2033-02-11T00:35:18+00:00 
```

{{</ tab >}}
{{< tab "Curl Command ">}}

```
cumulus@switch:~$ curl -u 'cumulus:cumulus' -k --request GET https://localhost:8765/nvue_v1/system/api?rev=2 -H "accept: application/json"
{
  "certificate": "self-signed",
  "listening-address": {
    "10.10.10.1": {},
    "10.10.20.1": {},
    "172.0.24.0": {},
    "localhost": {}
  },
  "port": 8888,
  "state": "enabled"
}
```

To show the configured listening address:

```
cumulus@switch:~$ curl -u 'cumulus:cumulus' -k --request GET https://localhost:8765/nvue_v1/system/api/listening-address?rev=2 -H "accept: application/json"
{
  "10.10.10.1": {},
  "10.10.20.1": {}
}
```

To show the certificates on the switch:

```
cumulus@switch:~$ curl -u 'cumulus:cumulus' -k --request GET https://localhost:8765/nvue_v1/system/api/certificate?rev=2 -H "accept: application/json"
{
  "tls-cert-1": {},
  "tls-cert-2": {}
}
```

To show information about a specific certificate, such as the serial number and how long the certificate is valid:

```
cumulus@switch:~$ curl -u 'cumulus:cumulus' -k --request GET https://localhost:8765/nvue_v1/system/api/certificate/tls-cert-1?rev=2 -H "accept: application/json"
{
  "serial-number": "67:03:3B:B4:6E:35:D3",
  "valid-from": "2023-02-14T00:35:18+00:00",
  "valid-to": "2033-02-11T00:35:18+00:00"
}
```

{{< /tab >}}
{{< /tabs >}}

### Run cURL Commands

You can run the cURL commands from the command line. Use the username and password for the switch. For example:

```
cumulus@switch:~$ curl  -u 'cumulus:cumulus' --insecure https://127.0.0.1:8765/nvue_v1/interface
{
  "eth0": {
    "ip": {
      "address": {
        "192.168.200.12/24": {}
      }
    },
    "link": {
      "mtu": 1500,
      "state": {
        "up": {}
      },
      "stats": {
        "carrier-transitions": 2,
        "in-bytes": 184151,
        "in-drops": 0,
        "in-errors": 0,
        "in-pkts": 2371,
        "out-bytes": 117506,
        "out-drops": 0,
        "out-errors": 0,
        "out-pkts": 762
      }
...
```

### Reserved Characters in cURL

If you use a reserved character from the following table in the cURL URI, you need to encode it with a percent.

{{<img src = "/images/cumulus-linux/curl-reserved.png">}}

{{%notice note%}}
Percent encoding for the space character is %20.
{{%/notice%}}

You can run the following python line of code that percent encodes the reserved character instead of manually encoding it.

In the following example, the python line of code percent encodes the colons (:) in the URI.

```
cumulus@switch:~$ PREFIX=$(python3 -c 'import urllib.parse; print(urllib.parse.quote("[144.2.1.2:6]:[5]:[0]:[2050:1:1:1::122/128]", safe=":"))')
```

```
cumulus@switch:~$ curl -k -u 'cumulus:NvidiaR0cks!' -X GET "https://localhost:8765//nvue_v1/vrf/default/router/bgp
/address-family/l2vpn-evpn/route/${PREFIX}"
{
  "advertised-to": {
    "swp1": {
      "hostname": "spine-1"
    },
    "swp2": {
      "hostname": "spine-2"
    },
    "swp3": {
      "hostname": "bordertor-11"
    },
    "swp4": {
      "hostname": "bordertor-12"
    }
  },
  "ethernet-tag": 0,
  "evpn-prefix-str": "[5]:[0]:[128]:[2050:1:1:1::122]",
  "ip": "2050:1:1:1::122",
  "path": {
    "1": {
      "aspath": {
        "650000": {}
      },
      "bestpath": {
        "from-as": 650000,
        "overall": "yes",
        "selection-reason": "First path received"
      },
      "ext-community": {
        "RT:60176:104001 ET:8 Rmac:00:01:00:00:02:08": {}
      },
      "flags": {
        "bestpath": {},
        "valid": {}
      },
      "flags-string": "*v",
      "last-update-time": 5265,
      "metric": 0,
      "nexthop": {
        "1": {
          "accessible": "on",
          "afi": "ipv4",
          "ip": "6.0.0.2",
          "metric": 0,
          "used": "on"
        }
      },
      "nexthop-count": 1,
      "origin": "IGP",
      "path-from": "external",
      "peer": {
        "hostname": "bordertor-12",
        "id": "fe80::202:ff:fe00:8",
        "interface": "swp4",
        "router-id": "6.0.0.2",
        "type": "external"
      },
      "valid": "on",
      "vni": {
        "104001": {}
      }
    }
  },
  "path-count": 1,
  "prefix": "2050:1:1:1::122/128",
  "rd": "144.2.1.2:6",
  "route-type": "5"
}
```

To percent encode more than one reserved character with the python line of code, use a comma separated list.

## API Use Cases

The following examples show the primary API uses cases.

### View a Configuration

Use the following example to obtain the current applied configuration on the switch. Change the `rev` argument to view any revision. Possible options for the `rev` argument include `startup`, `pending`, `operational`, and `applied`.

{{< tabs "ViewConfig">}}
{{< tab "Curl Command ">}}

```
cumulus@switch:~$ curl -k -u cumulus:cumulus -X GET "https://127.0.0.1:8765/nvue_v1/?rev=applied&filled=false"
"acl": {}, 
  "bridge": { 
    "domain": { 
      "br_default": { 
        "encap": "802.1Q", 
        "mac-address": "auto", 
        "multicast": { 
          "snooping": { 
            "enable": "off" 
          } 
        }, 
        "stp": { 
          "priority": 32768, 
          "state": { 
            "up": {} 
          } 
        }, 
        "type": "vlan-aware", 
        "untagged": 1, 
        "vlan": { 
          "10": { 
            "multicast": { 
...  
```

Certain configurations, such as interfaces, bonds, VLANs, and transceivers, use a range. By default, the range configurations show in unexpanded format. To show the range configurations in expanded format (each item shows individually), add the `expand=true` query parameter. For example `curl -k -u cumulus:cumulus -X GET "https://127.0.0.1:8765/nvue_v1/?rev=applied&filled=false&expand=true"`

{{< /tab >}}
{{< tab "Python Code ">}}

```
#!/usr/bin/env python3

import requests
from requests.auth import HTTPBasicAuth
import json
import time

auth = HTTPBasicAuth(username="cumulus", password="password")
nvue_end_point = "https://127.0.0.1:8765/nvue_v1"
mime_header = {"Content-Type": "application/json"}

if __name__ == "__main__":
    r = requests.get(url=nvue_end_point + "/?rev=applied&filled=false",
                     auth=auth,
                     verify=False)
    print("=======Current Applied Revision=======")
    print(json.dumps(r.json(), indent=2))
```

{{< /tab >}}
{{< tab "NVUE CLI ">}}

```
cumulus@switch:~$ nv config show
- set: 
    bridge: 
      domain: 
        br_default: 
          type: vlan-aware 
          vlan: 
            '10': 
              vni: 
                '10': {} 
            '20': 
              vni: 
                '20': {} 
            '30': 
              vni: 
                '30': {} 
    evpn: 
      enable: on 
    mlag: 
      backup: 
        10.10.10.2: {} 
      enable: on 
      init-delay: 10 
      mac-address: 44:38:39:BE:EF:AA 
... 
```

{{< /tab >}}
{{< /tabs >}}

### View Specific Configuration

To view a specific piece of configuration on the switch, provide the `search-path` query parameter in the root level GET request.

The `search-path` can be either:
- Separated with spaces (`vrf default router bgp address-family ipv6-unicast`).
- Separated with slashes (`vrf/default/router/bgp/address-family/ipv6-unicast`).

For any path that does not resolve to an actual subtree of the configuration, NVUE shows the error message `Error: The provided search-path is invalid and could not be resolved to a configuration subtree`.

The following examples show configuration in space-separated format and slash-separated format.

```
cumulus@switch:~$ curl -u 'cumulus:NvidiaR0cks!' -G --data-urlencode "search-path=vrf default router bgp address-family ipv6-unicast" --insecure -X GET 'https://127.0.0.1:8765/nvue_v1/?rev=applied&filled=False'
{
  "vrf": {
    "default": {
      "router": {
        "bgp": {
          "address-family": {
            "ipv6-unicast": {
              "route-export": {
                "to-evpn": {
                  "state": "enabled"
                }
              },
              "state": "enabled"
            }
          }
        }
      }
    }
  }
}
```

```
cumulus@switch:~$ curl -u 'cumulus:NvidiaR0cks!' -G --data-urlencode "search-path=vrf/default/router/bgp/address-family/ipv6-unicast" --insecure -X GET 'https://127.0.0.1:8765/nvue_v1/?rev=applied&filled=False'
{
  "vrf": {
    "default": {
      "router": {
        "bgp": {
          "address-family": {
            "ipv6-unicast": {
              "route-export": {
                "to-evpn": {
                  "state": "enabled"
                }
              },
              "state": "enabled"
            }
          }
        }
      }
    }
  }
}
```

### Replace an Entire Configuration

To replace an entire configuration:

1. Create a new revision ID with a POST:

   ```
   cumulus@switch:~$ curl -u 'cumulus:cumulus' --insecure -X POST https://127.0.0.1:8765/nvue_v1/revision
   {
    "1": {
      "state": "pending",
      "transition": {
        "issue": {},
        "progress": ""
      }
    }
   }
   ```

2. Record the revision ID. In the above example, the revision ID is `"1"`.

3. Do a root patch to delete the whole configuration.
   ```
   cumulus@switch:~$ curl -u 'cumulus:cumulus' -d '{}' -H 'Content-Type: application/json' -k -X DELETE https://127.0.0.1:8765/nvue_v1/?rev=1
   {}
   ```

4. Do a root patch to update the switch with the new configuration.

   <div class=scroll>

   ```
   cumulus@switch:~$ curl -u 'cumulus:cumulus' -d '{
      "system": {
        "hostname": "switch01"
      },
      "bridge": {
        "domain": {
          "br_default": {
            "type": "vlan-aware",
            "vlan": {
              "10": {
                "vni": {
                  "10": {}
                  }
                },
              "20": {
                "vni": {
                  "20": {}
                }
              },
              "30": {
                "vni": {
                  "30": {}
                }
              }
            }
          }
        }
      },
      "interface": {
        "eth0": {
          "ip": {
            "address": {
              "192.168.200.6/24": {}
            },
            "vrf": "mgmt"
          },
          "type": "eth"
        },
        "lo": {
          "ip": {
            "address": {
              "10.10.10.1/32": {}
            }
          },
          "type": "loopback"
        },
        "swp51": {
          "link": {
            "state": {
              "up": {}
            }
          },
          "type": "swp"
        },
        "swp52": {
          "link": {
            "state": {
              "up": {}
            }
          },
          "type": "swp"
        },
        "swp53": {
          "link": {
            "state": {
              "up": {}
            }
          },
          "type": "swp"
        },
        "swp54": {
          "link": {
            "state": {
              "up": {}
            }
          },
          "type": "swp"
        }
      },
      "mlag": {
        "backup": {
          "10.10.10.2": {}
        },
        "enable": "on",
        "init-delay": 10,
        "mac-address": "44:38:39:BE:EF:AA",
        "peer-ip": "linklocal",
        "priority": 1000
      }
      "router": {
        "bgp": {
          "enable": "on"
        },
        "vrr": {
          "enable": "on"
        }
      },
      "service": {},
      "vrf": {
        "mgmt": {
          "router": {
            "static": {
              "0.0.0.0/0": {
                "address-family": "ipv4-unicast",
                "via": {
                  "192.168.200.1": {
                    "type": "ipv4-address"
                  }
                }
              }
            }
          }
        }
      }
    }' -H 'Content-Type: application/json' -k -X PATCH https://127.0.0.1:8765/nvue_v1/?rev=1
   {}
   ```
   </div>

5. Apply the changes with a PATCH to the revision changeset.

   {{< tabs "ApplyRootPatchConfigChange">}}
{{< tab "Curl Command ">}}

```
cumulus@switch:~$ curl -u 'cumulus:cumulus' -H 'Content-Type:application/json' -d '{"state": "apply", "auto-prompt": {"ays": "ays_yes"}}' -k -X PATCH https://127.0.0.1:8765/nvue_v1/revision/1
{
  "state": "apply",
  "transition": {
    "issue": {},
    "progress": ""
  }
}
```

{{</ tab >}}
{{< tab "NVUE CLI ">}}

```
cumulus@switch:~$ nv config apply
```

{{</ tab >}}
{{</ tabs>}}

6. Review the status of the apply and the configuration:

   {{< tabs "ReviewRootPatchConfigChange">}}
{{< tab "Curl Command ">}}

```
cumulus@switch:~$ curl -u 'cumulus:cumulus' -k -X GET https://127.0.0.1:8765/nvue_v1/revision/1
{
  "state": "applied",
  "transition": {
    "issue": {},
    "progress": ""
  }
}
```

```
cumulus@switch:~$ curl -u 'cumulus:cumulus' --insecure https://127.0.0.1:8765/nvue_v1/system
{
 "build": "Cumulus Linux 5.4.0",
 "hostname": "switch01",
 "timezone": "Etc/UTC",
 "uptime": 763
}
cumulus@switch:~$ curl -u 'cumulus:cumulus' --insecure https://127.0.0.1:8765/nvue_v1/bridge/domain/br_default/vlan/10
{
 "multicast": {
   "snooping": {
     "querier": {
       "source-ip": "0.0.0.0"
     }
   }
 },
 "ptp": {
   "enable": "off"
 },
 "vni": {
   "10": {
     "flooding": {
       "enable": "auto"
     },
     "mac-learning": "off"
   }
 }
```

{{</ tab >}}
{{< tab "Python Code ">}}

<div class=scroll>

```
#!/usr/bin/env python3

import requests
from requests.auth import HTTPBasicAuth
import json
import time

auth = HTTPBasicAuth(username="cumulus", password="password")
nvue_end_point = "https://127.0.0.1:8765/nvue_v1"
mime_header = {"Content-Type": "application/json"}

DUMMY_SLEEP = 5  # In seconds
POLL_APPLIED = 1  # in seconds
RETRIES = 10

def print_request(r: requests.Request):
    print("=======Request=======")
    print("URL:", r.url)
    print("Headers:", r.headers)
    print("Body:", r.body)

def print_response(r: requests.Response):
    print("=======Response=======")
    print("Headers:", r.headers)
    print("Body:", json.dumps(r.json(), indent=2))

def create_nvue_changest():
    r = requests.post(url=nvue_end_point + "/revision",
                      auth=auth,
                      verify=False)
    print_request(r.request)
    print_response(r)
    response = r.json()
    changeset = response.popitem()[0]
    return changeset

def apply_nvue_changeset(changeset):
    apply_payload = {"state": "apply", "auto-prompt": {"ays": "ays_yes"}}
    url = nvue_end_point + "/revision/" + requests.utils.quote(changeset,
                                                               safe="")
    r = requests.patch(url=url,
                       auth=auth,
                       verify=False,
                       data=json.dumps(apply_payload),
                       headers=mime_header)
    print_request(r.request)
    print_response(r)

def is_config_applied(changeset) -> bool:
    # Check if the configuration was indeed applied
    global RETRIES
    global POLL_APPLIED
    retries = RETRIES
    while retries > 0:
        r = requests.get(url=nvue_end_point + "/revision/" + requests.utils.quote(changeset, safe=""),
                         auth=auth,
                         verify=False)
        response = r.json()
        print(response)
        if response["state"] in ("applied", "applied_and_saved"):
            return True
        retries -= 1
        time.sleep(POLL_APPLIED)

    return False

def apply_new_config(path,payload):
    # Create a new revision ID
    changeset = create_nvue_changest()
    print("Using NVUE Changeset: '{}'".format(changeset))

    # Delete existing configuration
    query_string = {"rev": changeset}
    r = requests.delete(url=nvue_end_point + path,
                       auth=auth,
                       verify=False,
                       params=query_string,
                       headers=mime_header)
    print_request(r.request)
    print_response(r)

    # Patch the new configuration
    
    query_string = {"rev": changeset}
    r = requests.patch(url=nvue_end_point + path,
                       auth=auth,
                       verify=False,
                       data=json.dumps(payload),
                       params=query_string,
                       headers=mime_header)
    print_request(r.request)
    print_response(r)

    # Apply the changes to the new revision changeset
    apply_nvue_changeset(changeset)

    # Check if the changeset was applied
    is_config_applied(changeset)

def nvue_get(path):
    r = requests.get(url=nvue_end_point + path,
                     auth=auth,
                     verify=False)
    print_request(r.request)
    print_response(r)

if __name__ == "__main__":
    payload = {
      "system": {
        "hostname": "switch01"
      },
      "bridge": {
        "domain": {
          "br_default": {
            "type": "vlan-aware",
            "vlan": {
              "10": {
                "vni": {
                  "10": {}
                  }
                },
              "20": {
                "vni": {
                  "20": {}
                }
              },
              "30": {
                "vni": {
                  "30": {}
                }
              }
            }
          }
        }
      },
      "interface": {
        "eth0": {
          "ip": {
            "address": {
              "192.168.200.6/24": {}
            },
            "vrf": "mgmt"
          },
          "type": "eth"
        },
        "lo": {
          "ip": {
            "address": {
              "10.10.10.1/32": {}
            }
          },
          "type": "loopback"
        },
        "swp51": {
          "link": {
            "state": {
              "up": {}
            }
          },
          "type": "swp"
        },
        "swp52": {
          "link": {
            "state": {
              "up": {}
            }
          },
          "type": "swp"
        },
        "swp53": {
          "link": {
            "state": {
              "up": {}
            }
          },
          "type": "swp"
        },
        "swp54": {
          "link": {
            "state": {
              "up": {}
            }
          },
          "type": "swp"
        }
      },
      "mlag": {
        "backup": {
          "10.10.10.2": {}
        },
        "enable": "on",
        "init-delay": 10,
        "mac-address": "44:38:39:BE:EF:AA",
        "peer-ip": "linklocal",
        "priority": 1000
      }
      "router": {
        "bgp": {
          "enable": "on"
        },
        "vrr": {
          "enable": "on"
        }
      },
      "service": {},
      "vrf": {
        "mgmt": {
          "router": {
            "static": {
              "0.0.0.0/0": {
                "address-family": "ipv4-unicast",
                "via": {
                  "192.168.200.1": {
                    "type": "ipv4-address"
                  }
                }
              }
            }
          }
        }
      }
    }
    apply_new_config("/",payload)
    time.sleep(DUMMY_SLEEP)
    print("=====Verifying some of the configurations=====")
    nvue_get("/system")
    nvue_get("/bridge/domain/br_default/vlan/10")
```

</div>

{{< /tab >}}
{{< tab "NVUE CLI ">}}

```
cumulus@switch:~$ nv show system
            operational          applied
--------  -------------------  -------
hostname  switch01             cumulus
build     Cumulus Linux 5.4.0
uptime    0:12:59
timezone  Etc/UTC
```

```
cumulus@switch:~$ nv show bridge domain br_default vlan 10

                 operational  applied  pending  description
---------------  -----------  -------  -------  ------------------------------------------------------
[vni]            10           10       10       L2 VNI
multicast
  snooping
    querier
      source-ip  0.0.0.0      0.0.0.0  0.0.0.0  Source IP to use when sending IGMP/MLD queries.
ptp
  enable         off          off      off      Turn the feature 'on' or 'off'.  The default is 'off'.
```

{{</ tab >}}
{{</ tabs>}}

### Make a Configuration Change

To make a configuration change:

1. Create a new revision ID with a POST:

   ```
   cumulus@switch:~$ curl -u 'cumulus:cumulus' --insecure -X POST https://127.0.0.1:8765/nvue_v1/revision
   {
      "2": {
      "state": "pending",
      "transition": {
        "issue": {},
        "progress": ""
      }
    }
   }
   ```

2. Record the revision ID. In the above example, the revision ID is `"2"`.

3. Make the change with a PATCH and link it to the revision ID:

   {{< tabs "MakeConfigChange">}}
{{< tab "Curl Command ">}}

```
cumulus@switch:~$ curl -u 'cumulus:cumulus' -d '{"99.99.99.99/32": {}}' -H 'Content-Type: application/json' -k -X PATCH https://127.0.0.1:8765/nvue_v1/interface/lo/ip/address?rev=2
{
  "99.99.99.99/32": {}
}
```

{{</ tab >}}
{{< tab "NVUE CLI ">}}

```
cumulus@switch:~$ nv set interface lo ip address 99.99.99.99/32
```

{{</ tab >}}
{{</ tabs>}}

4. Apply the changes with a PATCH to the revision changeset:

   {{< tabs "ApplyConfigChange">}}
{{< tab "Curl Command ">}}

```
cumulus@switch:~$ curl -u 'cumulus:cumulus' -H 'Content-Type:application/json' -k -X PATCH https://127.0.0.1:8765/nvue_v1/revision/2
{
  "state": "apply",
  "transition": {
    "issue": {},
    "progress": ""
  }
}
```

{{</ tab >}}
{{< tab "NVUE CLI ">}}

```
cumulus@switch:~$ nv config apply
```

{{</ tab >}}
{{</ tabs>}}

5. Review the status of the apply and the configuration:

   {{< tabs "ReviewConfigChange">}}
{{< tab "Curl Command ">}}

```
cumulus@switch:~$ curl -u 'cumulus:cumulus' -k -X GET https://127.0.0.1:8765/nvue_v1/revision/2
{
  "state": "applied",
  "transition": {
    "issue": {},
    "progress": ""
  }
}
```

```
cumulus@switch:~$ curl -u 'cumulus:cumulus' --insecure https://127.0.0.1:8765/nvue_v1/interface/lo/ip/address
{
  "127.0.0.1/8": {},
  "99.99.99.99/32": {},
  "::1/128": {}
}
```
{{</ tab >}}
{{< tab "Python Code ">}}

<div class=scroll>

```
#!/usr/bin/env python3

import requests
from requests.auth import HTTPBasicAuth
import json
import time

auth = HTTPBasicAuth(username="cumulus", password="password")
nvue_end_point = "https://127.0.0.1:8765/nvue_v1"
mime_header = {"Content-Type": "application/json"}

DUMMY_SLEEP = 5  # In seconds
POLL_APPLIED = 1  # in seconds
RETRIES = 10

def print_request(r: requests.Request):
    print("=======Request=======")
    print("URL:", r.url)
    print("Headers:", r.headers)
    print("Body:", r.body)

def print_response(r: requests.Response):
    print("=======Response=======")
    print("Headers:", r.headers)
    print("Body:", json.dumps(r.json(), indent=2))

def create_nvue_changest():
    r = requests.post(url=nvue_end_point + "/revision",
                      auth=auth,
                      verify=False)
    print_request(r.request)
    print_response(r)
    response = r.json()
    changeset = response.popitem()[0]
    return changeset

def apply_nvue_changeset(changeset):
    apply_payload = {"state": "apply", "auto-prompt": {"ays": "ays_yes"}}
    url = nvue_end_point + "/revision/" + requests.utils.quote(changeset,
                                                               safe="")
    r = requests.patch(url=url,
                       auth=auth,
                       verify=False,
                       data=json.dumps(apply_payload),
                       headers=mime_header)
    print_request(r.request)
    print_response(r)

def is_config_applied(changeset) -> bool:
    # Check if the configuration was indeed applied
    global RETRIES
    global POLL_APPLIED
    retries = RETRIES
    while retries > 0:
        r = requests.get(url=nvue_end_point + "/revision/" + requests.utils.quote(changeset, safe=""),
                         auth=auth,
                         verify=False)
        response = r.json()
        print(response)
        if response["state"] in ("applied", "applied_and_saved"):
            return True
        retries -= 1
        time.sleep(POLL_APPLIED)

    return False

def apply_new_config(path,payload):
    # Create a new revision ID
    changeset = create_nvue_changest()
    print("Using NVUE Changeset: '{}'".format(changeset))

    # Delete existing configuration
    query_string = {"rev": changeset}
    r = requests.delete(url=nvue_end_point + path,
                       auth=auth,
                       verify=False,
                       params=query_string,
                       headers=mime_header)
    print_request(r.request)
    print_response(r)

    # Patch the new configuration
    
    query_string = {"rev": changeset}
    r = requests.patch(url=nvue_end_point + path,
                       auth=auth,
                       verify=False,
                       data=json.dumps(payload),
                       params=query_string,
                       headers=mime_header)
    print_request(r.request)
    print_response(r)

    # Apply the changes to the new revision changeset
    apply_nvue_changeset(changeset)

    # Check if the changeset was applied
    is_config_applied(changeset)

def nvue_get(path):
    r = requests.get(url=nvue_end_point + path,
                     auth=auth,
                     verify=False)
    print_request(r.request)
    print_response(r)

if __name__ == "__main__":
    payload = {
        "99.99.99.99/32": {}
    }
    apply_new_config("/interface/lo/ip/address",payload)
    time.sleep(DUMMY_SLEEP)
    nvue_get("/interface/lo/ip/address")
```

</div>

{{< /tab >}}
{{< tab "NVUE CLI ">}}

```
cumulus@switch:~$ nv show interface lo ip address
   
-------------
99.99.99.99/32
127.0.0.1/8
::1/128
```

{{</ tab >}}
{{</ tabs>}}

{{%notice note%}}
When auto save is enabled, the revision state moves through `pending`, `apply`, `verifying`, `readying`, `ready_check`, `reloading`, and `auto_save`, and then ends in `applied_and_saved` instead of `applied`. Both `applied` and `applied_and_saved` mean that NVUE applied the change, so the Python example treats either state as success.
{{%/notice%}}

### View Differences Between Configurations

To view differences between configurations, run the API `GET /nvue_v1/<resource>?rev=<rev-A>&diff=<rev-B>` method with the configurations you want to `diff`. This method is equivalent to the NVUE `nv config diff <rev-A> <rev-B>` command.

To see the difference between the startup revision and the applied revision:

```
cumulus@switch:~$ curl -u 'cumulus:cumulus' --insecure -X GET /nvue_v1/interface?rev=startup&diff=applied
```

To see the difference between revision 1 and revision 2:

```
cumulus@switch:~$ curl -u 'cumulus:cumulus' --insecure -X GET /nvue_v1/<resource>?rev=1&diff=2
```

You can change the order of the revisions; for example, `GET /nvue_v1/<resource>?rev=2&diff=1`.

Certain configurations, such as interfaces, bonds, VLANs, and transceivers, use a range. By default, the range configurations show in unexpanded format. To show the range configurations in expanded format (each item shows individually), add the `expand=true` query parameter. For example `curl -u 'cumulus:cumulus' --insecure -X GET /nvue_v1/interface?rev=startup&diff=applied&expand=true"`

## Verify Configuration Before Applying

The NVUE API provides a `dry-run` field for the apply endpoint so that you can validate configuration without reloading services or modifying the running system state. The API response shows any errors so that you can resolve them before applying the configuration.

The `dry-run` field provides two modes:
  - `brief` shows basic verification in the response (equivalent to the NVUE `nv config verify` command).
  - `verbose` includes staged files and scheduled services in the response.

The following example shows `dry-run` in `brief` mode:

```
cumulus@switch:~$ curl -u 'cumulus:cumulus' -d '{"state":"apply","state-controls":{"dry-run": "brief"}}' -H 'Content-Type:application/json' --insecure -X PATCH https://127.0.0.1:8765/nvue_v1/revision/6
```

The following example shows `dry-run` in `verbose` mode:

```
cumulus@switch:~$ curl -u 'cumulus:cumulus' -d '{"state":"apply","state-controls":{"dry-run": "verbose"}}' -H 'Content-Type:application/json' --insecure -X PATCH https://127.0.0.1:8765/nvue_v1/revision/6
```

The API response shows:
- `dry_run_complete` if verification succeeded. The configuration is valid and successfully staged.
- `invalid` if configuration validation failed with syntax, schema, or logic errors.
- `verify_error` if an exception occurred during verification.
- `ready_error` if an exception occurred during ready-apply.

The failure states and their error messages are identical to those returned during a normal `nv config apply` operation.

### Troubleshoot Configuration Changes

When a configuration change fails, you see an error in the change request.

**Configuration Fails Because of a Dependency**

If you stage a configuration but it fails because of a dependency, the failure shows the reason. In the following example, the change fails because the BGP router ID is not set.

```
cumulus@switch:~$ curl -u 'cumulus:cumulus' --insecure https://127.0.0.1:8765/nvue_v1/revision/6
{
  "state": "invalid",
  "transition": {
    "issue": {
      "0": {
        "code": "config_invalid",
        "data": {
          "location": "router.bgp.enable",
          "reason": "BGP requires router-id to be set globally or in the VRF.\n"
        },
        "message": "Config invalid at router.bgp.enable: BGP requires router-id to be set globally or in the VRF.\n",
        "severity": "error"
      }
    },
    "progress": "Invalid config"
  }
}
```

The staged configuration is missing `router-id`.

```
cumulus@switch:~$ curl -u 'cumulus:cumulus' --insecure https://127.0.0.1:8765/nvue_v1/vrf/default/router/bgp?rev=6
{
  "autonomous-system": 65999,
  "enable": "on"
}
```

**Configuration Apply Fails with Warnings**

In some cases, such as the first push with NVUE or if you change a file manually instead of using NVUE, you see a warning prompt and the apply fails.

```
cumulus@switch:~$ curl -u 'cumulus:cumulus' --insecure -X GET https://127.0.0.1:8765/nvue_v1/revision/6
{
  "6": {
    "state": "ays_fail",
    "transition": {
      "issue": {
        "0": {
          "code": "client_timeout",
          "data": {},
          "message": "Timeout while waiting for client response",
          "severity": "error"
        }
      },
      "progress": "Aborted apply after warnings"
    }
  }
```

To resolve this issue, observe the failures or errors, then inspect the configuration that you are trying to apply. After you resolve the errors, retry the API. If you prefer to overlook the errors and force an apply, add `"auto-prompt":{"ays": "ays_yes"}` to the configuration apply.

```
cumulus@switch:~$ curl -u 'cumulus:cumulus' -d '{"state":"apply","auto-prompt":{"ays": "ays_yes"}}' -H 'Content-Type:application/json' --insecure -X PATCH https://127.0.0.1:8765/nvue_v1/revision/6
```

### Save a Configuration

To save an applied configuration change to the startup configuration file (`/etc/nvue.d/startup.yaml`) so that the changes persist after a reboot, use a PATCH to the applied revision with the `save` state.

{{< tabs "SaveConfig">}}
{{< tab "Curl Command ">}}

```
cumulus@switch:~$ curl -u 'cumulus:cumulus' -k -X PATCH -d '{"state": "save", "auto-prompt": {"ays": "ays_yes"}}' -H 'Content-Type: application/json'  https://127.0.0.1:8765/nvue_v1/revision/applied 
{ 
  "state": "save",
  "transition": {
    "issue": {},
    "progress": ""
  }
}
```

{{< /tab >}}
{{< tab "Python Code ">}}

<div class="scroll">

```
#!/usr/bin/env python3

import requests
from requests.auth import HTTPBasicAuth
import json
import time

auth = HTTPBasicAuth(username="cumulus", password="password")
nvue_end_point = "https://127.0.0.1:8765/nvue_v1"
mime_header = {"Content-Type": "application/json"}

DUMMY_SLEEP = 5  # In seconds
POLL_APPLIED = 1  # in seconds
RETRIES = 10

def print_request(r: requests.Request):
    print("=======Request=======")
    print("URL:", r.url)
    print("Headers:", r.headers)
    print("Body:", r.body)

def print_response(r: requests.Response):
    print("=======Response=======")
    print("Headers:", r.headers)
    print("Body:", json.dumps(r.json(), indent=2))

def save_nvue_changeset():
    apply_payload = {"state": "save", "auto-prompt": {"ays": "ays_yes"}}
    url = nvue_end_point + "/revision/applied"
    r = requests.patch(url=url,
                       auth=auth,
                       verify=False,
                       data=json.dumps(apply_payload),
                       headers=mime_header)
    print_request(r.request)
    print_response(r)

if __name__ == "__main__":
    save_nvue_changeset()
```

</div>

{{< /tab >}}
{{< tab "NVUE CLI ">}}

```
cumulus@switch:~$ nv config save
saved
```

{{< /tab >}}
{{< /tabs >}}

### Unset a Configuration Change

To unset a configuration change, use the `null` value to the key. For example, to delete `vlan100` from a switch, use the following syntax:

```
cumulus@switch:~$ curl -u 'cumulus:cumulus' -d '{"vlan100":null}' -H 'Content-Type: application/json' --insecure -X PATCH https://127.0.0.1:8765/nvue_v1/interface/rev=4
```

When you unset a change, you must still use the `PATCH` action. The value indicates removal of the entry. The data is `{"vlan100":null}` with the PATCH action.

### Patch a Batch of Configuration Commands

You can patch a batch of NVUE commands into a configuration revision from a plaintext file. The following example patches the list of commands in plaintext file `commands.txt` into revision 10:

```
curl -u 'cumulus:cumulus' --insecure \ 
  -X PATCH \ 
  -H "Content-Type: text/plain" \ 
  https://localhost:8765/nvue_v1/?rev=10 \ 
 --data-binary @commands.txt 
 ```

{{%notice note%}}
- Only `nv set` and `nv unset` commands are supported when patching commands from a plaintext file.
- Configuring snippets through this method is unsupported.
- Commands that result in an interactive prompt are not supported.
{{%/notice%}}

### Use the API for Active Monitoring

The example below fetches the counters for `interface swp1`.

{{< tabs "ActiveMonitoring" >}}
{{< tab "Curl Command" >}}

```
cumulus@switch:~$ curl -u 'cumulus:cumulus' -k -X GET https://127.0.0.1:8765/nvue_v1/interface/swp1/link/stats
{
  "carrier-transitions": 6,
  "in-bytes": 293771538,
  "in-drops": 0,
  "in-errors": 0,
  "in-pkts": 2321737,
  "out-bytes": 366068936,
  "out-drops": 0,
  "out-errors": 0,
  "out-pkts": 3536629
}
```

{{< /tab >}}
{{< tab "Python Code" >}}

```
#!/usr/bin/env python3

import requests
from requests.auth import HTTPBasicAuth
import json
import time

auth = HTTPBasicAuth(username="cumulus", password="password")
nvue_end_point = "https://127.0.0.1:8765/nvue_v1"
mime_header = {"Content-Type": "application/json"}

if __name__ == "__main__":
    r = requests.get(url=nvue_end_point + "/interface/swp1/link/stats",
                     auth=auth,
                     verify=False)
    print("=======Interface swp1 Statistics=======")
    print(json.dumps(r.json(), indent=2))
```

{{< /tab >}}
{{< tab "NVUE CLI" >}}

```
cumulus@switch:~$ nv show interface swp1 link stats
                     operational  applied  pending  description
-------------------  -----------  -------  -------  ----------------------------------------------------------------------
carrier-transitions  6                              Number of times the interface state has transitioned between up and...
in-bytes             280.15 MB                      total number of bytes received on the interface
in-drops             0                              number of received packets dropped
in-errors            0                              number of received packets with errors
in-pkts              2321659                        total number of packets received on the interface
out-bytes            349.10 MB                      total number of bytes transmitted out of the interface
out-drops            0                              The number of outbound packets that were chosen to be discarded eve...
out-errors           0                              The number of outbound packets that could not be transmitted becaus...
out-pkts             3536508                        total number of packets transmitted out of the interface
```

{{< /tab >}}
{{< /tabs >}}

### Retrieve View Types

NVUE provides views for certain `show` commands. A view is a subset of information.

To see the views available for a show command, run the command with `--view` and press TAB:

```
cumulus@switch:~$ nv show interface --view <<TAB>>
acl-statistics            dot1x-ipv6-summary        qos-congestion-control
ber                       dot1x-summary             qos-profile
bond-members              down                      qos-roce-counters
bonds                     link-tracking             qos-roce-status
brief                     lldp                      qos-roce-status-pool-map
carrier-stats             lldp-detail               rates
counters                  mac                       small
debounce-counters         mlag-cc                   status
description               neighbor                  svi
detail                    neighbor-detail           synce-counters
dom                       physical                  up
dot1x-counters            port-security             vrf
```

```
cumulus@switch:~$ nv show vrf default router rib ipv4 route --view <<TAB>>
brief   detail
```

To retrieve view types through the REST API, you use the `curl -u 'cumulus:CumulusLinux!' -k -X GET http://path?view=<brief>` syntax. For example, the equivalent REST API method for the NVUE `nv show vrf <vrf-id> router rib ipv4 route --view=brief` command is:

```
cumulus@switch:~$ curl -u 'cumulus:CumulusLinux!' -k -X GET https://127.0.0.1:8765/nvue_v1/vrf/BLUE/router/rib/ipv4/route?view=brief
```

The equivalent REST API method for the NVUE `nv show interface --view=acl-statistics` command is:

```
cumulus@switch:~$ curl -u 'cumulus:CumulusLinux!' -k -X GET https://127.0.0.1:8765/nvue_v1/interface?view=acl-statistics
```

For a query with a view that does not exist. The API returns a `400 Bad Request` error and displays all the defined views for that endpoint.

You can also provide `include` and `omit` parameters in a query to include or omit certain attributes in a response.

{{%notice note%}}
You cannot use both `view=` and `include` or `omit` parameters in the same API method. For example, the following REST API method returns an error:

```
cumulus@switch:~$ curl -u 'cumulus:CumulusLinux!' --insecure -X GET "https://127.0.0.1:8765/nvue_v1/vrf/default/router/rib/ipv4/route?include=/*/route-entry/*/protocol,/*/route-entry/*/nexthop-group-id,/*/route-entry/*/uptime&view=brief"
```
{{%/notice%}}

The following example returns all the routes in the routing table and includes all attributes (the API request does not contain include or omit options):

```
cumulus@switch:~$ curl -u 'cumulus:CumulusLinux!' --insecure -X GET https://127.0.0.1:8765/nvue_v1/vrf/default/router/rib/ipv4/route
{
  "10.0.1.12/32": {
    "route-entry": {
      "1": {
        "distance": 0,
        "flags": {
          "fib-selected": {},
          "installed": {},
          "offloaded": {},
          "selected": {}
        },
        "flags-string": "*Sio",
        "metric": 0,
        "nexthop-group-id": 12,
        "protocol": "connected",
        "uptime": "2024-10-18T22:27:35Z"
      }
    }
  },
  "10.0.1.34/32": {
    "route-entry": {
      "1": {
        "distance": 20,
        "flags": {
          "fib-selected": {},
          "installed": {},
          "selected": {}
        },
        "flags-string": "*Si",
        "metric": 0,
        "nexthop-group-id": 45,
        "protocol": "bgp",
        "uptime": "2024-10-18T22:27:39Z"
      }
    }
  },
  "10.0.1.255/32": {
    "route-entry": {
      "1": {
        "distance": 20,
        "flags": {
          "fib-selected": {},
          "installed": {},
          "selected": {}
        },
        "flags-string": "*Si",
        "metric": 0,
        "nexthop-group-id": 38,
        "protocol": "bgp",
        "uptime": "2024-10-18T22:27:39Z"
      }
    }
  },
  "10.10.10.1/32": {
    "route-entry": {
      "1": {
        "distance": 20,
        "flags": {
          "fib-selected": {},
          "installed": {},
          "selected": {}
        },
        "flags-string": "*Si",
        "metric": 0,
        "nexthop-group-id": 45,
        "protocol": "bgp",
        "uptime": "2024-10-18T22:27:39Z"
      }
    }
  },
  "10.10.10.2/32": {
    "route-entry": {
      "1": {
        "distance": 20,
        "flags": {
          "fib-selected": {},
          "installed": {},
          "selected": {}
        },
        "flags-string": "*Si",
        "metric": 0,
        "nexthop-group-id": 38,
        "protocol": "bgp",
        "uptime": "2024-10-18T22:27:39Z"
      }
    }
  },
  "10.10.10.3/32": {
    "route-entry": {
      "1": {
        "distance": 20,
        "flags": {
          "fib-selected": {},
          "installed": {},
          "selected": {}
        },
        "flags-string": "*Si",
        "metric": 0,
        "nexthop-group-id": 34,
        "protocol": "bgp",
        "uptime": "2024-10-18T22:27:38Z"
    }
  }
}
```

The following example returns all the routes in the routing table but only includes the protocol, uptime, and `nexthop-group-id` attributes:

```
cumulus@switch:~$ curl -u 'cumulus:CumulusLinux!' --insecure -X GET "https://127.0.0.1:8765/nvue_v1/vrf/default/router/rib/ipv4/route?include=/*/route-entry/*/protocol,/*/route-entry/*/nexthop-group-id,/*/route-entry/*/uptime"
{
  "10.0.1.12/32": {
    "route-entry": {
      "1": {
        "nexthop-group-id": 12,
        "protocol": "connected",
        "uptime": "2024-10-18T22:27:35Z"
      }
    }
  },
  "10.0.1.34/32": {
    "route-entry": {
      "1": {
        "nexthop-group-id": 45,
        "protocol": "bgp",
        "uptime": "2024-10-18T22:27:39Z"
      }
    }
  },
  "10.0.1.255/32": {
    "route-entry": {
      "1": {
        "nexthop-group-id": 38,
        "protocol": "bgp",
        "uptime": "2024-10-18T22:27:39Z"
      }
    }
  },
  "10.10.10.1/32": {
    "route-entry": {
      "1": {
        "nexthop-group-id": 45,
        "protocol": "bgp",
        "uptime": "2024-10-18T22:27:39Z"
      }
    }
  },
  "10.10.10.2/32": {
    "route-entry": {
      "1": {
        "nexthop-group-id": 38,
        "protocol": "bgp",
        "uptime": "2024-10-18T22:27:39Z"
      }
    }
  },
  "10.10.10.3/32": {
    "route-entry": {
      "1": {
        "nexthop-group-id": 34,
        "protocol": "bgp",
        "uptime": "2024-10-18T22:27:38Z"
      }
    }
  }
}
```

The following example returns all the routes in routing table but omits all other attributes (`nexthop-group-id`, `protocol`, `uptime`, `distance`, `metrics`, and `flags`):

```
cumulus@switch:~$ curl -u 'cumulus:CumulusLinux!' --insecure -X GET https://127.0.0.1:8765/nvue_v1/vrf/default/router/rib/ipv4/route?omit=/*/*
{
  "10.0.1.12/32": {},
  "10.0.1.34/32": {},
  "10.0.1.255/32": {},
  "10.10.10.1/32": {},
  "10.10.10.2/32": {},
  "10.10.10.3/32": {}
}
```

{{%notice note%}}
The API `GET` operation output matches the operational revision view (equivalent to `nv show --rev=operational`) and omits unset fields that the default `nv show` output shows.
{{%/notice%}}

### Use Filters in a Query

You can use filters to show specific information in a query with the `curl -u '<username>:<password>' -k -X GET http://path?filter=<filter>` syntax. The following example is the equivalent REST API method for the NVUE `nv show interface --filter type=svi` command, which shows all SVIs configured on the switch:

```
cumulus@switch:~$ curl -u 'cumulus:CumulusLinux!' --insecure -X GET 'https://127.0.0.1:8765/nvue_v1/interface?filter=type=svi'
{
  "vlan10": {
    "base-interface": "br_default",
    "ifindex": 13,
    "ip": {
      "address": {
        "fe80::201:ff:fe00:1408/64": {}
      }
    },
    "link": {
      "admin-status": "up",
      "flag": {
        "broadcast": {},
        "lower-up": {},
        "multicast": {},
        "up": {}
      },
      "mac-address": "00:01:00:00:14:08",
      "mtu": 9216,
      "oper-status": "up",
      "oper-status-last-change": "2025/08/26 20:39:03.188",
      "protodown": "disabled",
      "state": {
        "up": {}
      },
      "stats": {
        "carrier-down-count": 0,
        "carrier-transitions": 1,
        "carrier-up-count": 1,
        "in-bytes": 15424,
        "in-drops": 0,
        "in-errors": 0,
        "in-pkts": 218,
        "out-bytes": 10466,
        "out-drops": 0,
        "out-errors": 0,
        "out-pkts": 123
      }
    },
    "type": "svi",
    "vlan": 10
  },
  "vlan20": {
    "base-interface": "br_default",
    "ifindex": 14,
    "ip": {
      "address": {
        "fe80::201:ff:fe00:1408/64": {}
      }
    },
    "link": {
      "admin-status": "up",
      "flag": {
        "broadcast": {},
        "lower-up": {},
        "multicast": {},
        "up": {}
      },
      "mac-address": "00:01:00:00:14:08",
      "mtu": 9216,
      "oper-status": "up",
      "oper-status-last-change": "2025/08/26 20:39:03.190",
      "protodown": "disabled",
      "state": {
        "up": {}
      },
      "stats": {
        "carrier-down-count": 0,
        "carrier-transitions": 1,
        "carrier-up-count": 1,
        "in-bytes": 2824,
        "in-drops": 0,
        "in-errors": 0,
        "in-pkts": 43,
        "out-bytes": 2210,
        "out-drops": 0,
        "out-errors": 0,
        "out-pkts": 27
      }
    },
    "type": "svi",
    "vlan": 20
  },
  "vlan30": {
    "base-interface": "br_default",
    "ifindex": 15,
    "ip": {
      "address": {
        "fe80::201:ff:fe00:1408/64": {}
      }
    },
    "link": {
      "admin-status": "up",
      "flag": {
        "broadcast": {},
        "lower-up": {},
        "multicast": {},
        "up": {}
      },
      "mac-address": "00:01:00:00:14:08",
      "mtu": 9216,
      "oper-status": "up",
      "oper-status-last-change": "2025/08/26 20:39:03.192",
      "protodown": "disabled",
      "state": {
        "up": {}
      },
      "stats": {
        "carrier-down-count": 0,
        "carrier-transitions": 1,
        "carrier-up-count": 1,
        "in-bytes": 2760,
        "in-drops": 0,
        "in-errors": 0,
        "in-pkts": 43,
        "out-bytes": 2296,
        "out-drops": 0,
        "out-errors": 0,
        "out-pkts": 28
      }
    },
    "type": "svi",
    "vlan": 30
  },
  "vlan40": {
    "base-interface": "br_default",
    "ifindex": 16,
    "ip": {
      "address": {
        "fe80::201:ff:fe00:1408/64": {}
      }
    },
    "link": {
      "admin-status": "up",
      "flag": {
        "broadcast": {},
        "lower-up": {},
        "multicast": {},
        "up": {}
      },
      "mac-address": "00:01:00:00:14:08",
      "mtu": 9216,
      "oper-status": "up",
      "oper-status-last-change": "2025/08/26 20:39:03.193",
      "protodown": "disabled",
      "state": {
        "up": {}
      },
      "stats": {
        "carrier-down-count": 0,
        "carrier-transitions": 1,
        "carrier-up-count": 1,
        "in-bytes": 7072,
        "in-drops": 0,
        "in-errors": 0,
        "in-pkts": 102,
        "out-bytes": 4962,
        "out-drops": 0,
        "out-errors": 0,
        "out-pkts": 59
      }
    },
    "type": "svi",
    "vlan": 40
  }
}
```

The following example is the equivalent REST API method for the NVUE `nv show interface --filter "type=bridge&mtu=9216"` command, which shows information for a bridge with MTU 9216:

```
cumulus@switch:~$ curl -u 'cumulus:CumulusLinux!' -G --data-urlencode "filter="mtu=9216'&'type=bridge"" --insecure -X GET 'https://127.0.0.1:8765/nvue_v1/interface'
{
  "br_default": {
    "ifindex": 12,
    "ip": {
      "address": {
        "fe80::201:ff:fe00:1408/64": {}
      }
    },
    "link": {
      "admin-status": "up",
      "flag": {
        "broadcast": {},
        "lower-up": {},
        "multicast": {},
        "up": {}
      },
      "mac-address": "00:01:00:00:14:08",
      "mtu": 9216,
      "oper-status": "up",
      "oper-status-last-change": "2025/08/26 20:39:02.439",
      "protodown": "disabled",
      "stats": {
        "carrier-down-count": 1,
        "carrier-transitions": 2,
        "carrier-up-count": 1,
        "in-bytes": 28320,
        "in-drops": 0,
        "in-errors": 0,
        "in-pkts": 410,
        "out-bytes": 20930,
        "out-drops": 0,
        "out-errors": 0,
        "out-pkts": 247
      }
    },
    "type": "bridge"
  }
}
```

The following example is the equivalent REST API method for the NVUE `nv show vrf default router rib ipv4 route --filter=protocol=bgp` command, which shows all BGP IPv4 routes in the routing table:

```
cumulus@switch:~$  curl -u 'cumulus:CumulusLinux!' --insecure -X GET 'https://127.0.0.1:8765/nvue_v1/vrf/default/router/rib/ipv4/route?filter=protocol=bgp'
{
  "10.10.0.250/32": {
    "route-entry": {
      "1": {
        "distance": 20,
        "flags": {
          "fib-selected": {},
          "installed": {},
          "selected": {}
        },
        "flags-string": "*Si",
        "metric": 0,
        "nexthop-group-id": 34,
        "protocol": "bgp",
        "table-id": 254,
        "uptime": "2025-08-26T20:39:05Z"
      }
    }
  },
  "10.10.1.1/32": {
    "route-entry": {
      "1": {
        "distance": 20,
        "flags": {
          "fib-selected": {},
          "installed": {},
          "selected": {}
        },
        "flags-string": "*Si",
        "metric": 0,
        "nexthop-group-id": 34,
        "protocol": "bgp",
        "table-id": 254,
        "uptime": "2025-08-26T20:39:05Z"
      }
    }
  },
  "10.10.2.11/32": {
    "route-entry": {
      "1": {
        "distance": 20,
        "flags": {
          "fib-selected": {},
          "installed": {},
          "selected": {}
        },
        "flags-string": "*Si",
        "metric": 0,
        "nexthop-group-id": 35,
        "protocol": "bgp",
        "table-id": 254,
        "uptime": "2025-08-26T20:39:05Z"
      }
    }
  },
  "10.10.2.12/32": {
    "route-entry": {
      "1": {
        "distance": 20,
        "flags": {
          "fib-selected": {},
          "installed": {},
          "selected": {}
        },
        "flags-string": "*Si",
        "metric": 0,
        "nexthop-group-id": 36,
        "protocol": "bgp",
        "table-id": 254,
        "uptime": "2025-08-26T20:39:05Z"
      }
    }
  },
  "10.10.3.12/32": {
    "route-entry": {
      "1": {
        "distance": 20,
        "flags": {
          "fib-selected": {},
          "installed": {},
          "selected": {}
        },
        "flags-string": "*Si",
        "metric": 0,
        "nexthop-group-id": 34,
        "protocol": "bgp",
        "table-id": 254,
        "uptime": "2025-08-26T20:39:06Z"
      }
    }
  },
  "10.10.3.13/32": {
    "route-entry": {
      "1": {
        "distance": 20,
        "flags": {
          "fib-selected": {},
          "installed": {},
          "selected": {}
        },
        "flags-string": "*Si",
        "metric": 0,
        "nexthop-group-id": 34,
        "protocol": "bgp",
        "table-id": 254,
        "uptime": "2025-08-26T20:39:05Z"
      }
    }
  },
  "10.10.3.14/32": {
    "route-entry": {
      "1": {
        "distance": 20,
        "flags": {
          "fib-selected": {},
          "installed": {},
          "selected": {}
        },
        "flags-string": "*Si",
        "metric": 0,
        "nexthop-group-id": 34,
        "protocol": "bgp",
        "table-id": 254,
        "uptime": "2025-08-26T20:39:06Z"
      }
    }
  }
}
```

The following example is the equivalent REST API method for the NVUE `nv show vrf default router rib ipv4 route --filter "protocol=bgp&nexthop-group-id=35|nexthop-group-id=36"` command, which shows BGP IPv4 routes in the routing table with the next hop group ID 35 or 36:

```
cumulus@switch:~$ curl -u 'cumulus:NvidiaR0cks!' -G --data-urlencode "filter="protocol=bgp'&'nexthop-group-id=35'|'nexthop-group-id=36"" --insecure -X GET 'https://127.0.0.1:8765/nvue_
v1/vrf/default/router/rib/ipv4/route'
{
  "10.10.2.11/32": {
    "route-entry": {
      "1": {
        "distance": 20,
        "flags": {
          "fib-selected": {},
          "installed": {},
          "selected": {}
        },
        "flags-string": "*Si",
        "metric": 0,
        "nexthop-group-id": 35,
        "protocol": "bgp",
        "uptime": "2025-08-26T20:39:05Z"
      }
    }
  },
  "10.10.2.12/32": {
    "route-entry": {
      "1": {
        "distance": 20,
        "flags": {
          "fib-selected": {},
          "installed": {},
          "selected": {}
        },
        "flags-string": "*Si",
        "metric": 0,
        "nexthop-group-id": 36,
        "protocol": "bgp",
        "uptime": "2025-08-26T20:39:05Z"
      }
    }
  }
}
```

### Convert CLI Changes to Use the API

You can take a configuration change from the CLI and use the API to configure the same set of changes.

1. Make your configuration changes on the system with the NVUE CLI.

   ```
   cumulus@switch:~$ nv set system hostname switch01
   cumulus@switch:~$ nv set interface lo ip address 99.99.99.99/32
   cumulus@switch:~$ nv set interface eth0 ip address 192.168.200.6/24
   cumulus@switch:~$ nv set interface bond0 bond member swp1-4
   ```

2. View the changes as a JSON blob.

   ```
   cumulus@switch:~$ nv config diff -o json
   [
     {
       "set": {
         "interface": {
           "bond0": {
             "bond": {
               "member": {
                 "swp1": {},
                 "swp2": {},
                 "swp3": {},
                 "swp4": {}
               }
             },
             "type": "bond"
           },
           "lo": {
             "ip": {
               "address": {
                 "99.99.99.99/32": {}
               }
             }
           }
         },
         "system": {
           "hostname": "switch01"
         }
       }
     }
   ]
   ```

3. Staple the JSON blob to a root patch request as the payload.

   <div class="scroll">

   ```
   cumulus@switch:~$ curl -u 'cumulus:cumulus' -d '{
         "interface": {
           "bond0": {
             "bond": {
               "member": {
                 "swp1": {},
                 "swp2": {},
                 "swp3": {},
                 "swp4": {}
               }
             },
             "type": "bond"
           },
           "lo": {
             "ip": {
               "address": {
                 "99.99.99.99/32": {}
               }
             }
           }
         },
         "system": {
           "hostname": "switch01"
         }
       }' -k -X PATCH https://127.0.0.1:8765/nvue_v1/?rev=3

   {
     "bridge": {
       "domain": {
         "br_default": {
           "type": "vlan-aware",
           "vlan": {
             "10": {
               "vni": {
                 "10": {}
               }
             },
             "20": {
               "vni": {
                 "20": {}
               }
             },
             "30": {
               "vni": {
                 "30": {}
               }
             }
           }
         }
       }
     },
     "evpn": {
       "enable": "on"
     },
     "interface": {
       "bond1": {
         "bond": {
           "lacp-bypass": "on",
           "member": {
             "swp1": {}
           },
   ...
   ```

   </div>

4. Apply the changes with a PATCH to the revision changeset.

   ```
   cumulus@switch:~$ curl -u 'cumulus:cumulus' -H 'Content-Type:application/json' -k -d '{"state": "apply", "auto-prompt": {"ays": "ays_yes"}}' -X PATCH https://127.0.0.1:8765/nvue_v1/revision/3
   {
     "state": "apply",
     "transition": {
       "issue": {},
       "progress": ""
     }
   }
   ```

5. Review the status of the apply and the configuration:

   {{< tabs "CLItoAPIReviewConfigChange">}}
{{< tab "Curl Command ">}}

   ```
   cumulus@switch:~$ curl -u 'cumulus:cumulus' -k -X GET https://127.0.0.1:8765/nvue_v1/revision/3
   {
     "state": "applied",
     "transition": {
       "issue": {},
       "progress": ""
     }
   }
   ```

{{</ tab >}}
{{< tab "Python Code ">}}

<div class=scroll>

```
#!/usr/bin/env python3

import requests
from requests.auth import HTTPBasicAuth
import json
import time

auth = HTTPBasicAuth(username="cumulus", password="password")
nvue_end_point = "https://127.0.0.1:8765/nvue_v1"
mime_header = {"Content-Type": "application/json"}

DUMMY_SLEEP = 5  # In seconds
POLL_APPLIED = 1  # in seconds
RETRIES = 10

def print_request(r: requests.Request):
    print("=======Request=======")
    print("URL:", r.url)
    print("Headers:", r.headers)
    print("Body:", r.body)

def print_response(r: requests.Response):
    print("=======Response=======")
    print("Headers:", r.headers)
    print("Body:", json.dumps(r.json(), indent=2))

def create_nvue_changest():
    r = requests.post(url=nvue_end_point + "/revision",
                      auth=auth,
                      verify=False)
    print_request(r.request)
    print_response(r)
    response = r.json()
    changeset = response.popitem()[0]
    return changeset

def apply_nvue_changeset(changeset):
    # apply_payload = {"state": "apply"}
    apply_payload = {"state": "apply", "auto-prompt": {"ays": "ays_yes"}}
    url = nvue_end_point + "/revision/" + requests.utils.quote(changeset,
                                                               safe="")
    r = requests.patch(url=url,
                       auth=auth,
                       verify=False,
                       data=json.dumps(apply_payload),
                       headers=mime_header)
    print_request(r.request)
    print_response(r)

def is_config_applied(changeset) -> bool:
    # Check if the configuration was indeed applied
    global RETRIES
    global POLL_APPLIED
    retries = RETRIES
    while retries > 0:
        r = requests.get(url=nvue_end_point + "/revision/" + requests.utils.quote(changeset, safe=""),
                         auth=auth,
                         verify=False)
        response = r.json()
        print(response)

        if response["state"] in ("applied", "applied_and_saved"):
            return True
        retries -= 1
        time.sleep(POLL_APPLIED)

    return False

def apply_new_config(path,payload):
    # Create a new revision ID
    changeset = create_nvue_changest()
    print("Using NVUE Changeset: '{}'".format(changeset))

    # Delete existing configuration
    query_string = {"rev": changeset}
    r = requests.delete(url=nvue_end_point + path,
                       auth=auth,
                       verify=False,
                       params=query_string,
                       headers=mime_header)
    print_request(r.request)
    print_response(r)

    # Patch the new configuration
    
    query_string = {"rev": changeset}
    r = requests.patch(url=nvue_end_point + path,
                       auth=auth,
                       verify=False,
                       data=json.dumps(payload),
                       params=query_string,
                       headers=mime_header)
    print_request(r.request)
    print_response(r)

    # Apply the changes to the new revision changeset
    apply_nvue_changeset(changeset)

    # Check if the changeset was applied
    is_config_applied(changeset)

def nvue_get(path):
    r = requests.get(url=nvue_end_point + path,
                     auth=auth,
                     verify=False)
    print_request(r.request)
    print_response(r)

if __name__ == "__main__":
    payload = {
      "interface": {
        "bond0": {
          "bond": {
            "member": {
              "swp1": {},
              "swp2": {},
              "swp3": {},
              "swp4": {}
            }
          },
          "type": "bond"
        },
        "lo": {
          "ip": {
            "address": {
              "99.99.99.99/32": {}
            }
          }
        }
      },
      "system": {
        "hostname": "switch01"
      }
    }
    apply_new_config("/",payload)
    time.sleep(DUMMY_SLEEP)
    nvue_get("/interface/bond0")
    nvue_get("/interface/lo")
    nvue_get("/system")

   ```

   </div>

{{</ tab >}}
{{</ tabs>}}

## API Examples

The following section provides practical API examples.

### Configure the System

To set the system hostname, pre-login or post-login message, and time zone on the switch, send a targeted API request to `/nvue_v1/system`.

{{< tabs "SystemConfig" >}}
{{< tab "Curl Command" >}}

```
cumulus@switch:~$ curl -u 'cumulus:cumulus' -d '{"system": {"hostname":"switch01","timezone":"America/Los_Angeles","message":{"pre-login":"Welcome to NVIDIA Cumulus Linux","post-login":"You have successfully logged in to switch01"}}}' -k -X PATCH https://127.0.0.1:8765/nvue_v1/?rev=4
```

{{< /tab >}}
{{< tab "Python Code" >}}

<div class=scroll>

```
#!/usr/bin/env python3

import requests
from requests.auth import HTTPBasicAuth
import json
import time

auth = HTTPBasicAuth(username="cumulus", password="password")
nvue_end_point = "https://127.0.0.1:8765/nvue_v1"
mime_header = {"Content-Type": "application/json"}

DUMMY_SLEEP = 5  # In seconds
POLL_APPLIED = 1  # in seconds
RETRIES = 10

def print_request(r: requests.Request):
    print("=======Request=======")
    print("URL:", r.url)
    print("Headers:", r.headers)
    print("Body:", r.body)

def print_response(r: requests.Response):
    print("=======Response=======")
    print("Headers:", r.headers)
    print("Body:", json.dumps(r.json(), indent=2))

def create_nvue_changest():
    r = requests.post(url=nvue_end_point + "/revision",
                      auth=auth,
                      verify=False)
    print_request(r.request)
    print_response(r)
    response = r.json()
    changeset = response.popitem()[0]
    return changeset

def apply_nvue_changeset(changeset):
    # apply_payload = {"state": "apply"}
    apply_payload = {"state": "apply", "auto-prompt": {"ays": "ays_yes"}}
    url = nvue_end_point + "/revision/" + requests.utils.quote(changeset,
                                                               safe="")
    r = requests.patch(url=url,
                       auth=auth,
                       verify=False,
                       data=json.dumps(apply_payload),
                       headers=mime_header)
    print_request(r.request)
    print_response(r)

def is_config_applied(changeset) -> bool:
    # Check if the configuration was indeed applied
    global RETRIES
    global POLL_APPLIED
    retries = RETRIES
    while retries > 0:
        r = requests.get(url=nvue_end_point + "/revision/" + requests.utils.quote(changeset, safe=""),
                         auth=auth,
                         verify=False)
        response = r.json()
        print(response)

        if response["state"] in ("applied", "applied_and_saved"):
            return True
        retries -= 1
        time.sleep(POLL_APPLIED)

    return False

def apply_new_config(path,payload):
    # Create a new revision ID
    changeset = create_nvue_changest()
    print("Using NVUE Changeset: '{}'".format(changeset))

    # Delete existing configuration
    query_string = {"rev": changeset}
    r = requests.delete(url=nvue_end_point + path,
                       auth=auth,
                       verify=False,
                       params=query_string,
                       headers=mime_header)
    print_request(r.request)
    print_response(r)

    # Patch the new configuration
    
    query_string = {"rev": changeset}
    r = requests.patch(url=nvue_end_point + path,
                       auth=auth,
                       verify=False,
                       data=json.dumps(payload),
                       params=query_string,
                       headers=mime_header)
    print_request(r.request)
    print_response(r)

    # Apply the changes to the new revision changeset
    apply_nvue_changeset(changeset)

    # Check if the changeset was applied
    is_config_applied(changeset)

def nvue_get(path):
    r = requests.get(url=nvue_end_point + path,
                     auth=auth,
                     verify=False)
    print_request(r.request)
    print_response(r)

if __name__ == "__main__":
    payload = {
      "system": 
      {
        "hostname":"switch01",
        "timezone":"America/Los_Angeles",
        "message":
        {
          "pre-login":"Welcome to NVIDIA Cumulus Linux",
          "post-login:"You have successfully logged in to switch01"
        }
      }
    }
    apply_new_config("/",payload) # Root patch
    time.sleep(DUMMY_SLEEP)
    nvue_get("/system")
   ```

</div>

{{< /tab >}}
{{< tab "NVUE CLI" >}}

```
cumulus@switch:~$ nv set system hostname switch01
cumulus@switch:~$ nv set system date-time timezone America/Los_Angeles
cumulus@switch:~$ nv set system message pre-login "Welcome to NVIDIA Cumulus Linux"
cumulus@switch:~$ nv set system message post-login "You have successfully logged into switch01"
```

{{< /tab >}}
{{< /tabs >}}

### Configure Services

To set up NTP, DNS, and SNMP on the switch, send a targeted API request to `/nvue_v1/service`.

{{< tabs "ServicesConfig" >}}
{{< tab "Curl Command" >}}

```
cumulus@switch:~$ curl -u 'cumulus:cumulus' -d '{"service": { "ntp": {"default":{"server":{"4.cumulusnetworks.pool.ntp.org":{"iburst":"on"}}}}, "dns": {"mgmt":{"server":{"192.168.1.100":{}}}}, "syslog": {"mgmt":{"server":{"192.168.1.120":{"port":8000}}}}}}' -k -X PATCH https://127.0.0.1:8765/nvue_v1/?rev=5
```

{{< /tab >}}
{{< tab "Python Code" >}}

<div class=scroll>

```
#!/usr/bin/env python3

import requests
from requests.auth import HTTPBasicAuth
import json
import time

auth = HTTPBasicAuth(username="cumulus", password="password")
nvue_end_point = "https://127.0.0.1:8765/nvue_v1"
mime_header = {"Content-Type": "application/json"}

DUMMY_SLEEP = 5  # In seconds
POLL_APPLIED = 1  # in seconds
RETRIES = 10

def print_request(r: requests.Request):
    print("=======Request=======")
    print("URL:", r.url)
    print("Headers:", r.headers)
    print("Body:", r.body)

def print_response(r: requests.Response):
    print("=======Response=======")
    print("Headers:", r.headers)
    print("Body:", json.dumps(r.json(), indent=2))

def create_nvue_changest():
    r = requests.post(url=nvue_end_point + "/revision",
                      auth=auth,
                      verify=False)
    print_request(r.request)
    print_response(r)
    response = r.json()
    changeset = response.popitem()[0]
    return changeset

def apply_nvue_changeset(changeset):
    # apply_payload = {"state": "apply"}
    apply_payload = {"state": "apply", "auto-prompt": {"ays": "ays_yes"}}
    url = nvue_end_point + "/revision/" + requests.utils.quote(changeset,
                                                               safe="")
    r = requests.patch(url=url,
                       auth=auth,
                       verify=False,
                       data=json.dumps(apply_payload),
                       headers=mime_header)
    print_request(r.request)
    print_response(r)

def is_config_applied(changeset) -> bool:
    # Check if the configuration was indeed applied
    global RETRIES
    global POLL_APPLIED
    retries = RETRIES
    while retries > 0:
        r = requests.get(url=nvue_end_point + "/revision/" + requests.utils.quote(changeset, safe=""),
                         auth=auth,
                         verify=False)
        response = r.json()
        print(response)

        if response["state"] in ("applied", "applied_and_saved"):
            return True
        retries -= 1
        time.sleep(POLL_APPLIED)

    return False

def apply_new_config(path,payload):
    # Create a new revision ID
    changeset = create_nvue_changest()
    print("Using NVUE Changeset: '{}'".format(changeset))

    # Delete existing configuration
    query_string = {"rev": changeset}
    r = requests.delete(url=nvue_end_point + path,
                       auth=auth,
                       verify=False,
                       params=query_string,
                       headers=mime_header)
    print_request(r.request)
    print_response(r)

    # Patch the new configuration
    
    query_string = {"rev": changeset}
    r = requests.patch(url=nvue_end_point + path,
                       auth=auth,
                       verify=False,
                       data=json.dumps(payload),
                       params=query_string,
                       headers=mime_header)
    print_request(r.request)
    print_response(r)

    # Apply the changes to the new revision changeset
    apply_nvue_changeset(changeset)

    # Check if the changeset was applied
    is_config_applied(changeset)

def nvue_get(path):
    r = requests.get(url=nvue_end_point + path,
                     auth=auth,
                     verify=False)
    print_request(r.request)
    print_response(r)

if __name__ == "__main__":
    payload = {
      "service":
      {
        "ntp":
        {
          "default":
          {
            "server:
            {
              "4.cumulusnetworks.pool.ntp.org":
              {
                "iburst":"on"
              }
            }
          }
        },
        "dns":
        {
          "mgmt":
          {
            "server:
            {
              "192.168.1.100":{}
            }
          }
        },
        "syslog":
        {
          "mgmt":
          {
            "server:
            {
              "192.168.1.120":
              {
                "port":8000
              }
            }
          }
        }
      }
    }
    apply_new_config("/",payload) # Root patch
    time.sleep(DUMMY_SLEEP)
    nvue_get("/service/ntp")
    nvue_get("/service/dns")
    nvue_get("/service/syslog")
   ```

   </div>

{{< /tab >}}
{{< tab "NVUE CLI" >}}

```
cumulus@switch:~$ nv set system ntp server 4.cumulusnetworks.pool.ntp.org iburst enabled
cumulus@switch:~$ nv set system dns server 192.168.1.100 vrf mgmt
cumulus@switch:~$ nv set system syslog server 192.168.1.120 port 8000
```

{{< /tab >}}
{{< /tabs >}}

### Configure Users

The following example creates a new user, then deletes the user.

{{< tabs "UsersConfig" >}}
{{< tab "Curl Command" >}}

This example creates a new user called `test1`.

```
cumulus@switch:~$ curl -u 'cumulus:cumulus' -d '{"system": {"aaa": {"user": {"test1": {"hashed-password":"72b28582708d749c6c82f3b3f226041f1bd37090281641eaeba8d44bd915d0042d609a92759d9f6fb96475cb0601cf428cd22613df8a53a09461e0b426cf0a35","role": "nvue-monitor","enable": "on","full-name": "Test User"}}}}}' -k -X PATCH https://127.0.0.1:8765/nvue_v1/?rev=5
```

This example deletes the `test1` user.

```
cumulus@switch:~$ curl -u 'cumulus:cumulus' -k -X DELETE https://127.0.0.1:8765/nvue_v1/system/aaa/user/test1?rev=6
```

This command shows information about the user account test1:

```
cumulus@switch:~$ curl  -u 'cumulus:cumulus' --insecure https://127.0.0.1:8765/nvue_v1/system/aaa/user/test1?
```

To see the hashed password for the user in the original form instead of with obfuscated values (asterisks), add `privileged=true`. You must have `sudo` privileges to view the hashed password.

```
cumulus@switch:~$ curl  -u 'cumulus:cumulus' --insecure https://127.0.0.1:8765//nvue_v1/system/aaa/user/test1? privileged=true
```

{{< /tab >}}
{{< tab "Python Code" >}}
<!-- vale off -->
<div class=scroll>

```
#!/usr/bin/env python3

import requests
from requests.auth import HTTPBasicAuth
import json
import time

auth = HTTPBasicAuth(username="cumulus", password="password")
nvue_end_point = "https://127.0.0.1:8765/nvue_v1"
mime_header = {"Content-Type": "application/json"}

DUMMY_SLEEP = 5  # In seconds
POLL_APPLIED = 1  # in seconds
RETRIES = 10

def print_request(r: requests.Request):
    print("=======Request=======")
    print("URL:", r.url)
    print("Headers:", r.headers)
    print("Body:", r.body)

def print_response(r: requests.Response):
    print("=======Response=======")
    print("Headers:", r.headers)
    print("Body:", json.dumps(r.json(), indent=2))

def create_nvue_changest():
    r = requests.post(url=nvue_end_point + "/revision",
                      auth=auth,
                      verify=False)
    print_request(r.request)
    print_response(r)
    response = r.json()
    changeset = response.popitem()[0]
    return changeset

def apply_nvue_changeset(changeset):
    # apply_payload = {"state": "apply"}
    apply_payload = {"state": "apply", "auto-prompt": {"ays": "ays_yes"}}
    url = nvue_end_point + "/revision/" + requests.utils.quote(changeset,
                                                               safe="")
    r = requests.patch(url=url,
                       auth=auth,
                       verify=False,
                       data=json.dumps(apply_payload),
                       headers=mime_header)
    print_request(r.request)
    print_response(r)

def is_config_applied(changeset) -> bool:
    # Check if the configuration was indeed applied
    global RETRIES
    global POLL_APPLIED
    retries = RETRIES
    while retries > 0:
        r = requests.get(url=nvue_end_point + "/revision/" + requests.utils.quote(changeset, safe=""),
                         auth=auth,
                         verify=False)
        response = r.json()
        print(response)

        if response["state"] in ("applied", "applied_and_saved"):
            return True
        retries -= 1
        time.sleep(POLL_APPLIED)

    return False

def apply_new_config(path,payload):
    # Create a new revision ID
    changeset = create_nvue_changest()
    print("Using NVUE Changeset: '{}'".format(changeset))

    # Delete existing configuration
    query_string = {"rev": changeset}
    r = requests.delete(url=nvue_end_point + path,
                       auth=auth,
                       verify=False,
                       params=query_string,
                       headers=mime_header)
    print_request(r.request)
    print_response(r)

    # Patch the new configuration
    
    query_string = {"rev": changeset}
    r = requests.patch(url=nvue_end_point + path,
                       auth=auth,
                       verify=False,
                       data=json.dumps(payload),
                       params=query_string,
                       headers=mime_header)
    print_request(r.request)
    print_response(r)

    # Apply the changes to the new revision changeset
    apply_nvue_changeset(changeset)

    # Check if the changeset was applied
    is_config_applied(changeset)

def delete_config(path):
    # Create an NVUE changeset
    changeset = create_nvue_changest()
    print("Using NVUE Changeset: '{}'".format(changeset))

    # Equivalent to JSON `null`
    payload = None

    # Stage the change
    query_string = {"rev": changeset}
    r = requests.delete(url=nvue_end_point + path,
                        auth=auth,
                        verify=False,
                        data=json.dumps(payload),
                        params=query_string,
                        headers=mime_header)
    print_request(r.request)
    print_response(r)

    # Apply the staged changeset
    apply_nvue_changeset(changeset)

    # Check if the changeset was applied
    is_config_applied(changeset)

def nvue_get(path):
    r = requests.get(url=nvue_end_point + path,
                     auth=auth,
                     verify=False)
    print_request(r.request)
    print_response(r)

if __name__ == "__main__":

    # Need to create a hashed password - The supported password
    # hashes are documented here:
    # https://docs.nvidia.com/networking-ethernet-software/cumulus-linux-55/System-Configuration/Authentication-Authorization-and-Accounting/User-Accounts/#hashed-passwords  # noqa
    # Here in this example, we use SHA-512
    import crypt
    hashed_password = crypt.crypt("hello$world#2023", salt=crypt.METHOD_SHA512)
    payload = {
        "system": {
            "aaa": {
                "user": {
                    "test1": {
                        "hashed-password": hashed_password,
                        "role": "nvue-monitor",
                        "enable": "on",
                        "full-name": "Test User",
                    }
                }
            }
        }
    }
    apply_new_config("/",payload) # Root patch
    time.sleep(DUMMY_SLEEP)
    nvue_get("/system/user/aaa")

    """Delete an existing user account using the AAA API."""
    delete_config("/system/aaa/user/test1")
    time.sleep(DUMMY_SLEEP)
    nvue_get("/system/user/aaa")
   ```

   </div>
<!-- vale on -->
{{< /tab >}}
{{< tab "NVUE CLI" >}}

This example creates a new user `test1`.

```
cumulus@switch:~$ nv set system aaa user test1
cumulus@switch:~$ nv set system aaa user test1 full-name "Test User" 
cumulus@switch:~$ nv set system aaa user test1 password "abcd@test"
cumulus@switch:~$ nv set system aaa user test1 role nvue-monitor
cumulus@switch:~$ nv set system aaa user test1 state enabled
```

This example deletes the user `test1`.

```
cumulus@switch:~$ nv unset system aaa user test1
```

This command shows information about the user account test1:

```
cumulus@switch:~$ nv show system aaa user test1
```

To see the hashed password for the user in the original form instead of with obfuscated values (asterisks), add the `--privileged` option to the `nv show system aaa user <user-id>` command. You must have `sudo` privileges to view the hashed password.

```
cumulus@switch:~$ nv show system aaa user test1 --privileged
```

{{< /tab >}}
{{< /tabs >}}

### Configure an Interface

The following example configures an interface.

{{< tabs "InterfaceConfig" >}}
{{< tab "Curl Command" >}}

```
cumulus@switch:~$ curl -u 'cumulus:cumulus' -k -d '{"swp1": {"link":{"state":{"up": {}}}}}' -H 'Content-Type: application/json' -k -X PATCH https://127.0.0.1:8765/nvue_v1/interface?rev=21
```

{{< /tab >}}
{{< tab "Python Code" >}}

<div class=scroll>

```
#!/usr/bin/env python3

import requests
from requests.auth import HTTPBasicAuth
import json
import time

auth = HTTPBasicAuth(username="cumulus", password="password")
nvue_end_point = "https://127.0.0.1:8765/nvue_v1"
mime_header = {"Content-Type": "application/json"}

DUMMY_SLEEP = 5  # In seconds
POLL_APPLIED = 1  # in seconds
RETRIES = 10

def print_request(r: requests.Request):
    print("=======Request=======")
    print("URL:", r.url)
    print("Headers:", r.headers)
    print("Body:", r.body)

def print_response(r: requests.Response):
    print("=======Response=======")
    print("Headers:", r.headers)
    print("Body:", json.dumps(r.json(), indent=2))

def create_nvue_changest():
    r = requests.post(url=nvue_end_point + "/revision",
                      auth=auth,
                      verify=False)
    print_request(r.request)
    print_response(r)
    response = r.json()
    changeset = response.popitem()[0]
    return changeset

def apply_nvue_changeset(changeset):
    # apply_payload = {"state": "apply"}
    apply_payload = {"state": "apply", "auto-prompt": {"ays": "ays_yes"}}
    url = nvue_end_point + "/revision/" + requests.utils.quote(changeset,
                                                               safe="")
    r = requests.patch(url=url,
                       auth=auth,
                       verify=False,
                       data=json.dumps(apply_payload),
                       headers=mime_header)
    print_request(r.request)
    print_response(r)

def is_config_applied(changeset) -> bool:
    # Check if the configuration was indeed applied
    global RETRIES
    global POLL_APPLIED
    retries = RETRIES
    while retries > 0:
        r = requests.get(url=nvue_end_point + "/revision/" + requests.utils.quote(changeset, safe=""),
                         auth=auth,
                         verify=False)
        response = r.json()
        print(response)

        if response["state"] in ("applied", "applied_and_saved"):
            return True
        retries -= 1
        time.sleep(POLL_APPLIED)

    return False

def apply_new_config(path,payload):
    # Create a new revision ID
    changeset = create_nvue_changest()
    print("Using NVUE Changeset: '{}'".format(changeset))

    # Delete existing configuration
    query_string = {"rev": changeset}
    r = requests.delete(url=nvue_end_point + path,
                       auth=auth,
                       verify=False,
                       params=query_string,
                       headers=mime_header)
    print_request(r.request)
    print_response(r)

    # Patch the new configuration
    
    query_string = {"rev": changeset}
    r = requests.patch(url=nvue_end_point + path,
                       auth=auth,
                       verify=False,
                       data=json.dumps(payload),
                       params=query_string,
                       headers=mime_header)
    print_request(r.request)
    print_response(r)

    # Apply the changes to the new revision changeset
    apply_nvue_changeset(changeset)

    # Check if the changeset was applied
    is_config_applied(changeset)

def nvue_get(path):
    r = requests.get(url=nvue_end_point + path,
                     auth=auth,
                     verify=False)
    print_request(r.request)
    print_response(r)

if __name__ == "__main__":
    payload = {
      "swp1":
      {
        "type":"swp",
        "link":
        {
          "state":"up"
          }
        }
      }
    apply_new_config("/interface",payload)
    time.sleep(DUMMY_SLEEP)
    nvue_get("/interface/swp1")
   ```

</div>

{{< /tab >}}
{{< tab "NVUE CLI" >}}

```
cumulus@switch:~$ nv set interface swp1
```

{{< /tab >}}
{{< /tabs >}}

### Configure a Bond

The following example configures a bond.

{{< tabs "BondConfig" >}}
{{< tab "Curl Command" >}}

<div class="scroll">

```
cumulus@switch:~$ curl -u 'cumulus:cumulus' -d '{"bond0": {"type":"bond","bond":{"member":{"swp1":{},"swp2":{},"swp3":{},"swp4":{}}}}}' -H 'Content-Type: application/json' -k -X PATCH https://127.0.0.1:8765/nvue_v1/interface?rev=7
{
  "bond0": {
    "bond": {
      "member": {
        "swp1": {},
        "swp2": {},
        "swp3": {},
        "swp4": {}
      }
    },
    "type": "bond"
  }
}
```

</div>

{{< /tab >}}
{{< tab "Python Code" >}}

<div class=scroll>

```
#!/usr/bin/env python3

import requests
from requests.auth import HTTPBasicAuth
import json
import time

auth = HTTPBasicAuth(username="cumulus", password="password")
nvue_end_point = "https://127.0.0.1:8765/nvue_v1"
mime_header = {"Content-Type": "application/json"}

DUMMY_SLEEP = 5  # In seconds
POLL_APPLIED = 1  # in seconds
RETRIES = 10

def print_request(r: requests.Request):
    print("=======Request=======")
    print("URL:", r.url)
    print("Headers:", r.headers)
    print("Body:", r.body)

def print_response(r: requests.Response):
    print("=======Response=======")
    print("Headers:", r.headers)
    print("Body:", json.dumps(r.json(), indent=2))

def create_nvue_changest():
    r = requests.post(url=nvue_end_point + "/revision",
                      auth=auth,
                      verify=False)
    print_request(r.request)
    print_response(r)
    response = r.json()
    changeset = response.popitem()[0]
    return changeset

def apply_nvue_changeset(changeset):
    # apply_payload = {"state": "apply"}
    apply_payload = {"state": "apply", "auto-prompt": {"ays": "ays_yes"}}
    url = nvue_end_point + "/revision/" + requests.utils.quote(changeset,
                                                               safe="")
    r = requests.patch(url=url,
                       auth=auth,
                       verify=False,
                       data=json.dumps(apply_payload),
                       headers=mime_header)
    print_request(r.request)
    print_response(r)

def is_config_applied(changeset) -> bool:
    # Check if the configuration was indeed applied
    global RETRIES
    global POLL_APPLIED
    retries = RETRIES
    while retries > 0:
        r = requests.get(url=nvue_end_point + "/revision/" + requests.utils.quote(changeset, safe=""),
                         auth=auth,
                         verify=False)
        response = r.json()
        print(response)

        if response["state"] in ("applied", "applied_and_saved"):
            return True
        retries -= 1
        time.sleep(POLL_APPLIED)

    return False

def apply_new_config(path,payload):
    # Create a new revision ID
    changeset = create_nvue_changest()
    print("Using NVUE Changeset: '{}'".format(changeset))

    # Delete existing configuration
    query_string = {"rev": changeset}
    r = requests.delete(url=nvue_end_point + path,
                       auth=auth,
                       verify=False,
                       params=query_string,
                       headers=mime_header)
    print_request(r.request)
    print_response(r)

    # Patch the new configuration
    
    query_string = {"rev": changeset}
    r = requests.patch(url=nvue_end_point + path,
                       auth=auth,
                       verify=False,
                       data=json.dumps(payload),
                       params=query_string,
                       headers=mime_header)
    print_request(r.request)
    print_response(r)

    # Apply the changes to the new revision changeset
    apply_nvue_changeset(changeset)

    # Check if the changeset was applied
    is_config_applied(changeset)

def nvue_get(path):
    r = requests.get(url=nvue_end_point + path,
                     auth=auth,
                     verify=False)
    print_request(r.request)
    print_response(r)

if __name__ == "__main__":
    payload = {
      "bond0":
      {
        "type":"bond",
        "bond":
        {
          "member":
          {
            "swp1":{},
            "swp2":{},
            "swp3":{},
            "swp4":{}
          }
        }
      }
    }
    apply_new_config("/interface",payload)
    time.sleep(DUMMY_SLEEP)
    nvue_get("/interface/bond0")
```

</div>

{{< /tab >}}
{{< tab "NVUE CLI" >}}

```
cumulus@switch:~$ nv set interface bond0 bond member swp1-4
```

{{< /tab >}}
{{< /tabs >}}

### Configure a Bridge

The following example configures a bridge.

{{< tabs "BridgeConfig" >}}
{{< tab "Curl Command" >}}

```
cumulus@switch:~$ curl -u 'cumulus:cumulus' -d '{"swp1": {"bridge":{"domain":{"br_default":{}}}},"swp2": {"bridge":{"domain":{"br_default":{}}}}}' -H 'Content-Type: application/json' -k -X PATCH https://127.0.0.1:8765/nvue_v1/interface?rev=21
{
  "swp1": {
    "bridge": {
      "domain": {
        "br_default": {}
      }
    },
    "type": "swp"
  },
  "swp2": {
    "bridge": {
      "domain": {
        "br_default": {}
      }
    },
    "type": "swp"
  }
}

cumulus@switch:~$ curl -u 'cumulus:cumulus' -d '{"untagged":1,"vlan":{"10":{},"20":{}}}' -H 'Content-Type: application/json' -k -X PATCH https://127.0.0.1:8765/nvue_v1/bridge/domain/br_default?rev=8
```
{
  "untagged": 1,
  "vlan": {
    "10": {},
    "20": {}
  }
}

{{< /tab >}}
{{< tab "Python Code" >}}

<div class=scroll>

```
#!/usr/bin/env python3

import requests
from requests.auth import HTTPBasicAuth
import json
import time

auth = HTTPBasicAuth(username="cumulus", password="password")
nvue_end_point = "https://127.0.0.1:8765/nvue_v1"
mime_header = {"Content-Type": "application/json"}

DUMMY_SLEEP = 5  # In seconds
POLL_APPLIED = 1  # in seconds
RETRIES = 10

def print_request(r: requests.Request):
    print("=======Request=======")
    print("URL:", r.url)
    print("Headers:", r.headers)
    print("Body:", r.body)

def print_response(r: requests.Response):
    print("=======Response=======")
    print("Headers:", r.headers)
    print("Body:", json.dumps(r.json(), indent=2))

def create_nvue_changest():
    r = requests.post(url=nvue_end_point + "/revision",
                      auth=auth,
                      verify=False)
    print_request(r.request)
    print_response(r)
    response = r.json()
    changeset = response.popitem()[0]
    return changeset

def apply_nvue_changeset(changeset):
    # apply_payload = {"state": "apply"}
    apply_payload = {"state": "apply", "auto-prompt": {"ays": "ays_yes"}}
    url = nvue_end_point + "/revision/" + requests.utils.quote(changeset,
                                                               safe="")
    r = requests.patch(url=url,
                       auth=auth,
                       verify=False,
                       data=json.dumps(apply_payload),
                       headers=mime_header)
    print_request(r.request)
    print_response(r)

def is_config_applied(changeset) -> bool:
    # Check if the configuration was indeed applied
    global RETRIES
    global POLL_APPLIED
    retries = RETRIES
    while retries > 0:
        r = requests.get(url=nvue_end_point + "/revision/" + requests.utils.quote(changeset, safe=""),
                         auth=auth,
                         verify=False)
        response = r.json()
        print(response)

        if response["state"] in ("applied", "applied_and_saved"):
            return True
        retries -= 1
        time.sleep(POLL_APPLIED)

    return False

def apply_new_config(path,payload):
    # Create a new revision ID
    changeset = create_nvue_changest()
    print("Using NVUE Changeset: '{}'".format(changeset))

    # Delete existing configuration
    query_string = {"rev": changeset}
    r = requests.delete(url=nvue_end_point + path,
                       auth=auth,
                       verify=False,
                       params=query_string,
                       headers=mime_header)
    print_request(r.request)
    print_response(r)

    # Patch the new configuration
    
    query_string = {"rev": changeset}
    r = requests.patch(url=nvue_end_point + path,
                       auth=auth,
                       verify=False,
                       data=json.dumps(payload),
                       params=query_string,
                       headers=mime_header)
    print_request(r.request)
    print_response(r)

    # Apply the changes to the new revision changeset
    apply_nvue_changeset(changeset)

    # Check if the changeset was applied
    is_config_applied(changeset)

def nvue_get(path):
    r = requests.get(url=nvue_end_point + path,
                     auth=auth,
                     verify=False)
    print_request(r.request)
    print_response(r)

if __name__ == "__main__":
    int_payload = {
      "swp1":
      {
        "bridge":
        {
          "domain":
          {
            "br_default":{}
          }
        },
        "swp2": 
        {
          "bridge":
          {
            "domain":
            {
              "br_default":{}
            }
          }
        }
      }
    }
    apply_new_config("/interface",int_payload)
    br_payload = {
      "untagged":1,
      "vlan":
      {
        "10":{},
        "20":{}
      }
    }
    apply_new_config("/bridge/domain/br_default",br_payload)
    time.sleep(DUMMY_SLEEP)
    nvue_get("/interface/swp1")
    nvue_get("/bridge/domain/br_default")
   ```

  </div>

{{< /tab >}}
{{< tab "NVUE CLI" >}}

```
cumulus@switch:~$ nv set interface swp1-2 bridge domain br_default
cumulus@switch:~$ nv set bridge domain br_default vlan 10,20
cumulus@switch:~$ nv set bridge domain br_default untagged 1
```

{{< /tab >}}
{{< /tabs >}}

### Configure BGP

The following example configures BGP.

{{< tabs "BGPConfig" >}}
{{< tab "Curl Command" >}}

```
cumulus@switch:~$ curl -u 'cumulus:cumulus' -d '{"bgp": {"autonomous-system": 65101,"router-id":"10.10.10.1"}}' -H 'Content-Type: application/json' -k -X PATCH https://127.0.0.1:8765/nvue_v1/router?rev=9
cumulus@switch:~$ curl -u 'cumulus:cumulus' -d '{"bgp":{"neighbor":{"swp51":{"remote-as":"external"}},"address-family":{"ipv4-unicast":{"network":{"10.10.10.1/32":{}}}}}}' -H 'Content-Type: application/json' -k -X PATCH https://127.0.0.1:8765/nvue_v1/vrf/default/router?rev=9
```

{{< /tab >}}
{{< tab "Python Code" >}}

<div class=scroll>

```
#!/usr/bin/env python3

import requests
from requests.auth import HTTPBasicAuth
import json
import time

auth = HTTPBasicAuth(username="cumulus", password="password")
nvue_end_point = "https://127.0.0.1:8765/nvue_v1"
mime_header = {"Content-Type": "application/json"}

DUMMY_SLEEP = 5  # In seconds
POLL_APPLIED = 1  # in seconds
RETRIES = 10

def print_request(r: requests.Request):
    print("=======Request=======")
    print("URL:", r.url)
    print("Headers:", r.headers)
    print("Body:", r.body)

def print_response(r: requests.Response):
    print("=======Response=======")
    print("Headers:", r.headers)
    print("Body:", json.dumps(r.json(), indent=2))

def create_nvue_changest():
    r = requests.post(url=nvue_end_point + "/revision",
                      auth=auth,
                      verify=False)
    print_request(r.request)
    print_response(r)
    response = r.json()
    changeset = response.popitem()[0]
    return changeset

def apply_nvue_changeset(changeset):
    # apply_payload = {"state": "apply"}
    apply_payload = {"state": "apply", "auto-prompt": {"ays": "ays_yes"}}
    url = nvue_end_point + "/revision/" + requests.utils.quote(changeset,
                                                               safe="")
    r = requests.patch(url=url,
                       auth=auth,
                       verify=False,
                       data=json.dumps(apply_payload),
                       headers=mime_header)
    print_request(r.request)
    print_response(r)

def is_config_applied(changeset) -> bool:
    # Check if the configuration was indeed applied
    global RETRIES
    global POLL_APPLIED
    retries = RETRIES
    while retries > 0:
        r = requests.get(url=nvue_end_point + "/revision/" + requests.utils.quote(changeset, safe=""),
                         auth=auth,
                         verify=False)
        response = r.json()
        print(response)

        if response["state"] in ("applied", "applied_and_saved"):
            return True
        retries -= 1
        time.sleep(POLL_APPLIED)

    return False

def apply_new_config(path,payload):
    # Create a new revision ID
    changeset = create_nvue_changest()
    print("Using NVUE Changeset: '{}'".format(changeset))

    # Delete existing configuration
    query_string = {"rev": changeset}
    r = requests.delete(url=nvue_end_point + path,
                       auth=auth,
                       verify=False,
                       params=query_string,
                       headers=mime_header)
    print_request(r.request)
    print_response(r)

    # Patch the new configuration
    
    query_string = {"rev": changeset}
    r = requests.patch(url=nvue_end_point + path,
                       auth=auth,
                       verify=False,
                       data=json.dumps(payload),
                       params=query_string,
                       headers=mime_header)
    print_request(r.request)
    print_response(r)

    # Apply the changes to the new revision changeset
    apply_nvue_changeset(changeset)

    # Check if the changeset was applied
    is_config_applied(changeset)

def nvue_get(path):
    r = requests.get(url=nvue_end_point + path,
                     auth=auth,
                     verify=False)
    print_request(r.request)
    print_response(r)

if __name__ == "__main__":
    rt_payload = {
      "bgp":
      {
        "autonomous-system": 65101,
        "router-id":"10.10.10.1"
      }
    }
    apply_new_config("/router",rt_payload)
    vrf_payload = {
      "bgp":
      {
        "neighbor":
        {
          "swp51":
          {
            "remote-as":"external"
          }
        },
        "address-family":
        {
          "ipv4-unicast":
          {
            "network":
            {
              "10.10.10.1/32":{}
            }
          }
        }
      }
    }
    apply_new_config("/vrf/default/router",vrf_payload)
    time.sleep(DUMMY_SLEEP)
    nvue_get("/router")
    nvue_get("/vrf/default/router")
```

</div>

{{< /tab >}}
{{< tab "NVUE CLI" >}}

```
cumulus@switch:~$ nv set router bgp autonomous-system 65101
cumulus@switch:~$ nv set router bgp router-id 10.10.10.1
cumulus@switch:~$ nv set vrf default router bgp neighbor swp51 remote-as external
cumulus@switch:~$ nv set vrf default router bgp address-family ipv4-unicast network 10.10.10.1/32
```

{{< /tab >}}
{{< /tabs >}}

### Action Operations

The NVUE action operations are ephemeral operations that do not modify the state of the configuration; they reset counters for interfaces, BGP, QoS buffers and pools, and remove conflicts from protodown MLAG bonds.

{{< tabs "ActionOperations" >}}
{{< tab "Curl Command" >}}

To clear counters on swp1:

```
cumulus@switch:~$ curl -u 'cumulus:cumulus' -H 'Content-Type:application/json' -d '{"@clear": {"state": "start", "parameters": {}}}' -k -X POST https://127.0.0.1:8765/nvue_v1/interface/swp1/counters
1
cumulus@switch:~$ curl -u 'cumulus:cumulus' -X GET https://127.0.0.1:8765/nvue_v1/action/1 -k
{"detail":"swp1 counters cleared.","http_status":200,"issue":[],"state":"action_success","status":"swp1 counters cleared.","timeout":60,"type":""}
```

To clear QoS buffers on swp1:

```
cumulus@switch:~$ curl -u 'cumulus:cumulus' -H 'Content-Type:application/json' -d '{"@clear": {"state": "start", "parameters": {}}}' -k -X POST https://127.0.0.1:8765/nvue_v1/interface/swp1/qos/buffer
2
cumulus@switch:~$ curl -u 'cumulus:cumulus'  -X GET https://127.0.0.1:8765/nvue_v1/action/2 -k
{"detail":"QoS buffers cleared on swp1.","http_status":200,"issue":[],"state":"action_success","status":"QoS buffers cleared on swp1.","timeout":60,"type":""}
```

{{< /tab >}}
{{< tab "Python Code" >}}

<div class=scroll>

```
#!/usr/bin/env python3

import requests
from requests.auth import HTTPBasicAuth
import json
import time

auth = HTTPBasicAuth(username="cumulus", password="password")
nvue_end_point = "https://127.0.0.1:8765/nvue_v1"
mime_header = {"Content-Type": "application/json"}

DUMMY_SLEEP = 5  # In seconds
POLL_APPLIED = 1  # in seconds
RETRIES = 10

def print_request(r: requests.Request):
    print("=======Request=======")
    print("URL:", r.url)
    print("Headers:", r.headers)
    print("Body:", r.body)

def print_response(r: requests.Response):
    print("=======Response=======")
    print("Headers:", r.headers)
    print("Body:", json.dumps(r.json(), indent=2))

def nvue_action():
    r = requests.post(url=nvue_end_point + path,
                      auth=auth,
                      verify=False,
                      data=json.dumps(apply_payload),
                      headers=mime_header)
    print_request(r.request)
    print_response(r)
    return response

def nvue_get(path):
    r = requests.get(url=nvue_end_point + path,
                     auth=auth,
                     verify=False)
    print_request(r.request)
    print_response(r)

if __name__ == "__main__":
    payload = {
      "@clear": 
      {
        "state": "start", 
        "parameters": {}
      }
    }
    action_id=nvue_action("/interface/swp1/qos/counter",payload)
    time.sleep(DUMMY_SLEEP)
    nvue_get(f"/action/{action_id}")
   
```

</div>

{{< /tab >}}
{{< tab "NVUE CLI" >}}

```
cumulus@switch:~$ nv action clear interface swp1 qos counter
```

{{< /tab >}}
{{< /tabs >}}

### Example Python Scripts

### Configuration example

In the following python example, the `full_config_example()` method sets the system pre-login message, enables BGP globally, and changes a few other configuration settings in a single bulk operation. The API end-point goes to the root node `/nvue_v1`. The `bridge_config_example()` method performs a targeted API request to `/nvue_v1/bridge/domain/<domain-id>` to set the `vlan-vni-offset` attribute.

{{< expand "Example Configuration Script" >}}

```
#!/usr/bin/env python3

import requests
from requests.auth import HTTPBasicAuth
import json
import time

auth = HTTPBasicAuth(username="vagrant", password="vagrant")
nvue_end_point = "https://127.0.0.1:8765/nvue_v1"
mime_header = {"Content-Type": "application/json"}

DUMMY_SLEEP = 5  # In seconds
POLL_APPLIED = 1  # in seconds
RETRIES = 10

def print_request(r: requests.Request):
    print("=======Request=======")
    print("URL:", r.url)
    print("Headers:", r.headers)
    print("Body:", r.body)

def print_response(r: requests.Response):
    print("=======Response=======")
    print("Headers:", r.headers)
    print("Body:", json.dumps(r.json(), indent=2))

def sanity():
    # Basic retrieval to check connectivity
    r = requests.get(url=nvue_end_point + "/system",
                     auth=auth,
                     verify=False)
    print_request(r.request)
    print_response(r)

def create_nvue_changest():
    r = requests.post(url=nvue_end_point + "/revision",
                      auth=auth,
                      verify=False)
    print_request(r.request)
    print_response(r)
    response = r.json()
    changeset = response.popitem()[0]
    return changeset

def apply_nvue_changeset(changeset):
    # apply_payload = {"state": "apply"}
    apply_payload = {"state": "apply", "auto-prompt": {"ays": "ays_yes"}}
    url = nvue_end_point + "/revision/" + requests.utils.quote(changeset,
                                                               safe="")
    r = requests.patch(url=url,
                       auth=auth,
                       verify=False,
                       data=json.dumps(apply_payload),
                       headers=mime_header)
    print_request(r.request)
    print_response(r)

def full_config_example():
    # Create an NVUE changeset
    changeset = create_nvue_changest()
    print("Using NVUE Changeset: '{}'".format(changeset))

    # https://www.asciiart.eu/comics/batman
    pre_login_message = u"""
                   ,.ood888888888888boo.,
              .od888P^""            ""^Y888bo.
          .od8P''   ..oood88888888booo.    ``Y8bo.
       .odP'"  .ood8888888888888888888888boo.  "`Ybo.
     .d8'   od8'd888888888f`8888't888888888b`8bo   `Yb.
    d8'  od8^   8888888888[  `'  ]8888888888   ^8bo  `8b
  .8P  d88'     8888888888P      Y8888888888     `88b  Y8.
 d8' .d8'       `Y88888888'      `88888888P'       `8b. `8b
.8P .88P            """"            """"            Y88. Y8.
88  888                                              888  88
88  888                                              888  88
88  888.        ..                        ..        .888  88
`8b `88b,     d8888b.od8bo.      .od8bo.d8888b     ,d88' d8'
 Y8. `Y88.    8888888888888b    d8888888888888    .88P' .8P
  `8b  Y88b.  `88888888888888  88888888888888'  .d88P  d8'
    Y8.  ^Y88bod8888888888888..8888888888888bod88P^  .8P
     `Y8.   ^Y888888888888888LS888888888888888P^   .8P'
       `^Yb.,  `^^Y8888888888888888888888P^^'  ,.dP^'
          `^Y8b..   ``^^^Y88888888P^^^'    ..d8P^'
              `^Y888bo.,            ,.od888P^'
                   "`^^Y888888888888P^^'"
"""

    # https://www.asciiart.eu/comics/superman
    post_login_message = u'''
        _____________________________________________
      //:::::::::::::::::::::::::::::::::::::::::::::\\
    //:::_______:::::::::________::::::::::_____:::::::\\
  //:::_/   _-"":::_--"""        """--_::::\_  ):::::::::\\
 //:::/    /:::::_"                    "-_:::\/:::::|^\:::\\
//:::/   /~::::::I__                      \:::::::::|  \:::\\
\\:::\   (::::::::::""""---___________     "--------"  /::://
 \\:::\  |::::::::::::::::::::::::::::""""==____      /::://
  \\:::"\/::::::::::::::::::::::::::::::::::::::\   /~::://
    \\:::::::::::::::::::::::::::::::::::::::::::)/~::://
      \\::::\""""""------_____::::::::::::::::::::::://
        \\:::"\               """""-----_____:::::://
          \\:::"\    __----__                )::://
            \\:::"\/~::::::::~\_         __/~:://
              \\::::::::::::::::""----""":::://
                \\::::::::::::::::::::::::://
                  \\:::\^""--._.--""^/::://
                    \\::"\         /":://
                      \\::"\     /":://
                        \\::"\_/":://
                          \\::::://
                            \\_//
                              "
'''

    # Prepare payload which configures a few
    # different switch configurations
    payload = {
        "interface":{
            "eth0":{
                "description": "management port"
            }
        },
        "router":{
            "bgp":{
                "enable":"on"
            }
        },
        "system":{
            "message":{
                "pre-login": pre_login_message,
                "post-login": post_login_message
            },
            "timezone": "Europe/Paris",
            "config": {
               "snippet": {
                   "test-flexible-snippet": {
                       "file": "/tmp/blah",
                       "content": "NVIDIA rocks"
                   },
                   "frr.conf": "hello world"
               }
            }
        },
        "service": {
            "ntp": {
                "mgmt": {
                    "listen": "eth0"
                }
            }
        }
    }
    # Stage the change
    query_string = {"rev": changeset}
    r = requests.patch(url=nvue_end_point + "/",  # Root patch
                       auth=auth,
                       verify=False,
                       data=json.dumps(payload),
                       params=query_string,
                       headers=mime_header)
    print_request(r.request)
    print_response(r)

    # Apply the staged changeset
    apply_nvue_changeset(changeset)

    # Check if the changeset was applied
    is_config_applied(changeset)

def bridge_config_example(domain_id):
    # Create an NVUE changeset
    changeset = create_nvue_changest()
    print("Using NVUE Changeset: '{}'".format(changeset))
    payload = {
        "vlan-vni-offset": 1000
    }

    # Stage the change
    query_string = {"rev": changeset}
    r = requests.patch(url=nvue_end_point + f"/bridge/domain/{domain_id}",
                       auth=auth,
                       verify=False,
                       data=json.dumps(payload),
                       params=query_string,
                       headers=mime_header)
    print_request(r.request)
    print_response(r)

    # Apply the staged changeset
    apply_nvue_changeset(changeset)

    # Check if the changeset was applied
    is_config_applied(changeset)

def message_get():
    # Get the system pre-login/post-login
    # message that was configured.
    r = requests.get(url=nvue_end_point + "/system/message",
                     auth=auth,
                     verify=False)
    print_request(r.request)
    print_response(r)

def is_config_applied(changeset) -> bool:
    # Check if the configuration was indeed applied
    global RETRIES
    global POLL_APPLIED
    retries = RETRIES
    while retries > 0:
        r = requests.get(url=nvue_end_point + "/revision/" + requests.utils.quote(changeset, safe=""),
                         auth=auth,
                         verify=False)
        response = r.json()
        print(response)

        if response["state"] in ("applied", "applied_and_saved"):
            return True
        retries -= 1
        time.sleep(POLL_APPLIED)

    return False

if __name__ == "__main__":
    sanity()
    time.sleep(DUMMY_SLEEP)
    full_config_example()
    time.sleep(DUMMY_SLEEP)
    bridge_config_example("br_default")
    time.sleep(DUMMY_SLEEP)
    message_get()
```

{{< /expand >}}

### Link manipulation example

In the following example, `get_link_status()` fetches the current running state of the switches passed as a parameter. The `link_status_down()` brings the down the `totalLinks` links between `leafs` and `spines` passed as parameters. It discovers the neighbor switches using LLDP and filters out the interfaces that are not 400G or swp. The `link_status_up()` brings the previously brought down `downLinks` up.

{{< expand "Link Status Manipulation Script" >}}

```
#!/usr/bin/env python3

import requests
from requests.auth import HTTPBasicAuth
import json
import time
from urllib3.exceptions import InsecureRequestWarning


auth = HTTPBasicAuth(username="vagrant", password="vagrant")
mime_header = {"Content-Type": "application/json"}

DUMMY_SLEEP = 5  # In seconds
POLL_APPLIED = 1  # in seconds
RETRIES = 10
 
# Suppress the warnings from urllib3
requests.packages.urllib3.disable_warnings(category=InsecureRequestWarning)

def print_request(r: requests.Request):
    print("API URL:", r.url)
    print("API Body:", r.body)

def print_response(r: requests.Response):
    print("API response:", json.dumps(r.json(), indent=2))

def create_nvue_changest(url):
    r = requests.post(url=url + "/revision",
                      auth=auth,
                      verify=False)
    print_response(r)
    response = r.json()
    changeset = response.popitem()[0]
    return changeset

def apply_nvue_changeset(url,changeset):
    apply_payload = {"state": "apply", "auto-prompt": {"ays": "ays_yes"}}
    url = url + "/revision/" + requests.utils.quote(changeset,
                                                               safe="")
    r = requests.patch(url=url,
                       auth=auth,
                       verify=False,
                       data=json.dumps(apply_payload),
                       headers=mime_header)
    print_response(r)

def is_config_applied(url,changeset) -> bool:
    # Check if the configuration was indeed applied
    global RETRIES
    global POLL_APPLIED
    retries = RETRIES
    while retries > 0:
        r = requests.get(url=url + "/revision/" + requests.utils.quote(changeset, safe=""),
                         auth=auth,
                         verify=False)
        response = r.json()

        if response["state"] in ("applied", "applied_and_saved"):
            return True
        retries -= 1
        time.sleep(POLL_APPLIED)
    return False

def apply_new_config(url,path,payload):
    # Create a new revision ID
    changeset = create_nvue_changest(url)
    print("Using NVUE Changeset: '{}'".format(changeset))

    # Patch the new configuration
    query_string = {"rev": changeset}
    r = requests.patch(url=url + path,
                       auth=auth,
                       verify=False,
                       data=json.dumps(payload),
                       params=query_string,
                       headers=mime_header)
    print_request(r.request)
    print_response(r)

    # Apply the changes to the new revision changeset
    apply_nvue_changeset(url,changeset)

    # Check if the changeset was applied
    is_config_applied(url,changeset)

def nvue_get(url,path):
    r = requests.get(url=url + path,
                     auth=auth,
                     verify=False)
    return(r.json())

def get_link_status(switches):
    print("===Current Link State===")
    for switch in switches:
        print("===Switch name: " + switch + "===")
        interfaces = nvue_get("https://" + switch + ":8765/nvue_v1","/interface")
        for interface in interfaces:
            if "swp" in interface:
                print("Interface: " + interface)
                for state in interfaces[interface]['link']['state']:
                    print("State: " + state)

def link_status_down(spines, leafs, totalLinks):
    # Bring down switch-leaf interfaces
    # Discover LLDP neighbor of the switch interfaces (swp with link speed 400G)
    # Collate interfaces per leaf eg: leaf01 = ["swp1s0","swp1s1"]
    discovery = {}
    leafDiscovery = {}
    for spine in spines:
        leafDiscovery[spine] = {}
        for leaf in leafs:
            leafDiscovery[spine][leaf] = []
        discovery[spine] = []
        interfaces = nvue_get("https://" + spine +":8765/nvue_v1","/interface?rev=operational")
        for interface in interfaces:
            if "swp" in interface and "speed" in interfaces[interface]["link"].keys():
                if interfaces[interface]["link"]["speed"] == "400G":
                    details = {}
                    details["LocalPort"] = interface
                    if "lldp" in interfaces[interface].keys():
                        for neighbor in interfaces[interface]["lldp"]["neighbor"]:
                            details["Neighbor"] = neighbor
                            details["RemotePort"] = interfaces[interface]["lldp"]["neighbor"][neighbor]['port']['name']
                            if neighbor in leafs:
                                leafDiscovery[spine][neighbor].append({"LocalPort": details["LocalPort"], "RemotePort": details["RemotePort"]})
                        discovery[spine].append(details)
                    else:
                        print(spine + " - " + interface + " - No neighbors found!")
                else:
                    print(spine + " - " + interface + " is not a 400G interface!")
            else:
                print(spine + " - " + interface + " is not a swp or/and we are unable to determine the link speed!")

    for switch in discovery:
        print("Switch name: " + switch)
        if not discovery[switch]:
            print("No neighbors found!")
        else:
            print("\nLocal port Neighbor Remote port\n---------- -------- -----------\n")
            for port in discovery[switch]:
                print(port["LocalPort"] + "  " + port["Neighbor"] + "  " + port["RemotePort"] + "\n")
        
    # Bring down the links
    downLinks = {}
    for spine in leafDiscovery:
        downLinks[spine] = []
        for leaf in leafDiscovery[spine]:
            downLinks[leaf] = []
            if not leafDiscovery[switch][leaf]:
                print("No link(s) between " + leaf + " and " + spine)
            else:
                spineBody = {}
                leafBody = {}
                print("===Bringing down " + str(totalLinks) + " link(s) between " + leaf + " and " + spine + "===")
                i = 0
                for interfaces in leafDiscovery[switch][leaf]:
                    if i < totalLinks:
                        # Build the spine int body
                        spineBody[interfaces['LocalPort']] = {'link':{'state':{interfaceState:{}}}}
                        downLinks[spine].append(interfaces['LocalPort'])
                        # Build the leaf int body
                        leafBody[interfaces['RemotePort']] = {'link':{'state':{interfaceState:{}}}}
                        downLinks[leaf].append(interfaces['RemotePort'])
                        i += 1
                    else:
                        break
                apply_new_config("https://" + spine + ":8765/nvue_v1","/interface",spineBody)
                apply_new_config("https://" + leaf + ":8765/nvue_v1","/interface",leafBody)
        return downLinks
 
def link_status_up(downLinks):
        # Bring the links up
        # The script assumes that the links were first brought down, and passed as a parameter
        for switch in downLinks:
            switchBody = {}
            print("===Bringing up the links on " + switch + "===")
            for interface in downLinks[switch]:
                switchBody[interface] = {'link':{'state':{interfaceState:{}}}}
            apply_new_config("https://" + switch + ":8765/nvue_v1","/interface",switchBody)

if __name__ == "__main__":
    switches = ['leaf01','leaf02','spine01']
    spines = ['spine01']
    leafs = ['leaf01', 'leaf02']
    time.sleep(DUMMY_SLEEP)
    get_link_status(switches)
    time.sleep(DUMMY_SLEEP)
    downLinks = link_status_down(spines, leafs, 1)
    time.sleep(DUMMY_SLEEP)
    link_status_up(downLinks)
    get_link_status(switches)

```

{{< /expand >}}

### Reboot example

In the following example, `switch_reboot()` reboots the switches passed as a parameter. The `issu_reboot()` triggers ISSU (In System Service Upgrade) on the switches passed as a parameter, and reboots the switch in the `reboot_mode` defined.

{{< expand "ISSU and Switch Reboot Script" >}}

```
#!/usr/bin/env python3

import requests
from requests.auth import HTTPBasicAuth
import json
import time
from urllib3.exceptions import InsecureRequestWarning


auth = HTTPBasicAuth(username="vagrant", password="vagrant")
mime_header = {"Content-Type": "application/json"}

DUMMY_SLEEP = 5  # In seconds
POLL_APPLIED = 1  # in seconds
RETRIES = 10
 
# Suppress the warnings from urllib3
requests.packages.urllib3.disable_warnings(category=InsecureRequestWarning)

def print_request(r: requests.Request):
    print("API URL:", r.url)
    print("API Body:", r.body)

def print_response(r: requests.Response):
    print("API response:", json.dumps(r.json(), indent=2))

def create_nvue_changest(url):
    r = requests.post(url=url + "/revision",
                      auth=auth,
                      verify=False)
    print_response(r)
    response = r.json()
    changeset = response.popitem()[0]
    return changeset

def apply_nvue_changeset(url,changeset):
    apply_payload = {"state": "apply", "auto-prompt": {"ays": "ays_yes"}}
    url = url + "/revision/" + requests.utils.quote(changeset,
                                                               safe="")
    r = requests.patch(url=url,
                       auth=auth,
                       verify=False,
                       data=json.dumps(apply_payload),
                       headers=mime_header)
    print_response(r)

def is_config_applied(url,changeset) -> bool:
    # Check if the configuration was indeed applied
    global RETRIES
    global POLL_APPLIED
    retries = RETRIES
    while retries > 0:
        r = requests.get(url=url + "/revision/" + requests.utils.quote(changeset, safe=""),
                         auth=auth,
                         verify=False)
        response = r.json()

        if response["state"] in ("applied", "applied_and_saved"):
            return True
        retries -= 1
        time.sleep(POLL_APPLIED)
    return False

def apply_new_config(url,path,payload):
    # Create a new revision ID
    changeset = create_nvue_changest(url)
    print("Using NVUE Changeset: '{}'".format(changeset))

    # Patch the new configuration
    query_string = {"rev": changeset}
    r = requests.patch(url=url + path,
                       auth=auth,
                       verify=False,
                       data=json.dumps(payload),
                       params=query_string,
                       headers=mime_header)
    print_request(r.request)
    print_response(r)

    # Apply the changes to the new revision changeset
    apply_nvue_changeset(url,changeset)

    # Check if the changeset was applied
    is_config_applied(url,changeset)

def nvue_post_action(url,payload):
    r = requests.post(url=url,
                    auth=auth,
                    verify=False,
                    data=json.dumps(payload),
                    headers=mime_header)
    print_request(r.request)
    print_response(r)

def nvue_get(url,path):
    r = requests.get(url=url + path,
                     auth=auth,
                     verify=False)
    return(r.json())

def switch_reboot(switches):
    for switch in switches:
        # Reboot the switch
        payload = {
            "@reboot":{
                "state":"start",
                "parameters":{
                    "no-confirm": True
                    }
                }
            }
        nvue_post_action("https://" + switch + ":8765/nvue_v1/system",payload)

        # Verify if switch is pingable
        hostUP = True
        time.sleep(DUMMY_SLEEP) # wait before reboot starts
        while hostUP:
            hostUP  = os.system(f"ping -c 1 {switch}") == 1
            time.sleep(POLL_APPLIED)
        print(json.dumps(nvue_get("https://" + switch + ":8765/nvue_v1","/system/reboot")["history"]["1"]))

def issu_reboot(switches, mode):
    for switch in switches:
        # Configure ISSU in fast/warm mode
        body = {
            "reboot":{
                "mode": mode
            }

        }
        apply_new_config("https://" + switch + ":8765/nvue_v1","/system",body)
        
    switch_reboot(switches)

if __name__ == "__main__":
    switches = ['leaf01','leaf02','spine01']
    issu_switches = ['spine01']
    time.sleep(DUMMY_SLEEP)
    switch_reboot(switches)
    time.sleep(DUMMY_SLEEP)
    issu_reboot(issu_switches, "fast")

```

{{< /expand >}}

## Try the API

To try out the NVUE REST API, use the {{<exlink url="https://air.nvidia.com/marketplace?demo_id=aa77bb13-6a7d-431c-9203-640510778beb" text="NVUE API Lab">}} available on NVIDIA DSX Air. The lab provides a basic example to help you get started. You can also try out the other examples in this document.

## Resources

For more information about using the NVUE REST API, reference the {{<exlink url="https://api-prod.nvidia.com/openapi-browser" text="NVUE API browser tool">}}. This tool is still under development. Please report any issues or feedback to nvue-openapi-browser-support@nvidia.com.

## Considerations

- Unlike the NVUE CLI, the NVUE API does not support configuring a plain text password for a user account; you must configure a hashed password for a user account with the NVUE API.
- If you need to make multiple updates on the switch, NVIDIA recommends you use a root patch, which can make configuration changes with fewer round trips to the switch. Running many specific NVUE PATCH APIs to set or unset objects requires many round trips to the switch to set up the HTTP connection, transfer payload and responses, manage network utilization, and so on.

## Related Information

- {{<exlink url="https://docs.nginx.com/" text="NGINX documentation">}}
- {{<exlink url="https://help.ubuntu.com/lts/serverguide/certificates-and-security.html" text="Ubuntu Certificates and Security documentation">}}
- {{<exlink url="https://pypi.org/project/requests/" text="Python requests module">}}
