##TLS/SSL

The XMPPStream automatically uses TLS if it is required by a XMPP Server. To start TLS regardless of whether it is optional or required by a XMPP server, set the `startTLSPolicy` property on `XMPPStream` to `XMPPStreamStartTLSPolicyRequired`

```objc
xmppStream.startTLSPolicy = XMPPStreamStartTLSPolicyRequired;
```

##Security Settings

Immediately prior to the stream being secured via TLS/SSL the `xmppStream:willSecureWithSettings:` method is called, within this method you can configure the following Stream Security Settings:

```objc
kCFStreamSSLLevel
kCFStreamSSLAllowsExpiredCertificates
kCFStreamSSLAllowsExpiredRoots
kCFStreamSSLAllowsAnyRoot
kCFStreamSSLValidatesCertificateChain
kCFStreamSSLPeerName
kCFStreamSSLCertificates
```
and the following GCDAsyncSocket Security Settings:

```objc
GCDAsyncSocketSSLCipherSuites
GCDAsyncSocketSSLDiffieHellmanParameters
GCDAsyncSocketSSLClientSideAuthentication
```

###Self Signed Certificates

To allow Self Signed Certificates, set the `kCFStreamSSLAllowsAnyRoot` setting to `@YES`:

```objc
- (void)xmppStream:(XMPPStream *)sender willSecureWithSettings:(NSMutableDictionary *)settings
{
    [settings setObject:@YES forKey:(NSString *)kCFStreamSSLAllowsAnyRoot];
}
```

###Host Name Mismatch
To allow certificates with a Host Name Mismatch, set the `kCFStreamSSLPeerName` setting to `[NSNull null]`:

```objc
- (void)xmppStream:(XMPPStream *)sender willSecureWithSettings:(NSMutableDictionary *)settings
{
    [settings setObject:[NSNull null] forKey:(NSString *)kCFStreamSSLPeerName];
}
```

###Cipher Suites

__This is an advanced setting, do not set this unless you understand the consequences.__

To set the supported Cipher Suites, set the `GCDAsyncSocketSSLCipherSuites` to an array of `NSNumber` each of which represents a `SSLCipherSuite`:

```objc
- (void)xmppStream:(XMPPStream *)sender willSecureWithSettings:(NSMutableDictionary *)settings
{
  NSMutableArray *cipherSuites = [NSMutableArray array];
  size_t numberOfCiphers = 0;
  
  SSLContextRef sslContext = SSLCreateContext(kCFAllocatorDefault, kSSLClientSide, kSSLStreamType);
  SSLGetNumberSupportedCiphers(sslContext, &numberOfCiphers);
  
  SSLCipherSuite ciphers[numberOfCiphers];
  
  SSLGetSupportedCiphers(sslContext, ciphers, &numberOfCiphers);
  
  for (NSUInteger index = 0; index < numberOfCiphers; index++) 
  {
    NSNumber *cipher = [NSNumber numberWithUnsignedShort:ciphers[index]];
    [cipherSuites addObject:cipher];
  }
  
  [settings setObject:cipherSuites forKey:GCDAsyncSocketSSLCipherSuites];
}
```