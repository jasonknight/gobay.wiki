I chose to use YAML (wrongly, but what is done is done) for the configuration. You are expected in SDK calls to provide a `[]byte` of YAML data to be unmarshalled. The main configuration sample is in `test_data/`.

### test.yml

```yaml
DevID: "1234567"
AppID: "777777"
CertID: "8asd8890"
CompatLevel: "570"
SiteID: "3"
EndPoint: http://ebay.com
EbayAuthToken: adkfanjsd'fjawoefnaldknadklfnasl;d vas'dlvnsdv''asndvnasldvnlsdnvlsak
Country: GB
Currency: GBP
PayPalEmailAddress: fake@faker.com
Language: en_GB
WarningLevel: High
Cache: ".cache"
```