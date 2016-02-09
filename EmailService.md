WSDL's file URI https://cryptic-mountain-16475.herokuapp.com/ws/mail?wsdl

### SOAP Services:

**sendMail(String address, String mailObject String mailContent)**

Example Request:

```xml
<Envelope xmlns="http://schemas.xmlsoap.org/soap/envelope/">
    <Body>
        <sendMail xmlns="http://ws.mail.introsde/">
            <arg0 xmlns="">example.test@domain.com</arg0>
            <arg1 xmlns="">Health Care System</arg1>
            <arg2 xmlns="">Hi! this is the NotificationService</arg2>
        </sendMail>gmail
    </Body>
</Envelope>

```

Response

```xml
<?xml version="1.0" ?>
<S:Envelope xmlns:S="http://schemas.xmlsoap.org/soap/envelope/">
    <S:Body>
        <ns2:sendMailResponse xmlns:ns2="http://ws.mail.introsde/">
            <return>0</return>
        </ns2:sendMailResponse>
    </S:Body>
</S:Envelope>
```