### Flow Data
Berikut untuk flow request dan response datanya:\
![Flow](https://github.com/SK-sep/Nicepay-CC/assets/34976610/04ba84c3-3756-4e68-83d2-a5d65bf82363)

### Register
Request dan Response dari FE (FrontEnd Kasir Pintar) ke BE( BackEnd Kasir Pintar) : \
Verb : ```POST```\
URL : ```localhost:8080/register```\
Request Body:
```
{
	"amt":"100",
	"goodsNm":"eska",
	"billingNm":"eskasop",
	"billingPhone":"02110680000",
	"billingEmail":"email@merchant.com",
	"billingAddr":"Jalan Bukit Berbunga 22",
	"billingCity":"Jakarta",
	"billingState":"DKI Jakarta",
	"billingPostCd":"12345",
	"billingCountry":"Indonesia",
	"deliveryNm":"dobleh@merchant.com",
	"deliveryPhone":"12345678",
	"deliveryAddr":"Jalan Bukit Berbunga 22",
	"deliveryCity":"Jakarta",
	"deliveryState":"DKI Jakarta",
	"deliveryPostCd":"12345",
	"deliveryCountry":"Indonesia",
	"cartData":"{\"count\":1,\"item\":[{\"img_url\":\"https:\/\/images.ctfassets.net\/od02wyo8cgm5\/14Njym0dRLAHaVJywF8WFL\/1910357dd0da0ae38b61bc8ad3db86e4\/cloudflyer_2-fw19-grey_lime-m-g1.png\",\"goods_name\":\"Shoe\",\"goods_detail\":\"Shoe\",\"goods_amt\":100]}",
    "description":"Test Pembelian Barang"
} 
```


Untuk Response sudah di pharse dan dapat disesuaikan dengan kebutuhan: 
```
{
    "amount": "100",
    "description": "Test Pembelian Barang",
    "noRef": "ORDITM20230804151436",
    "payMethod": "01",
    "resultCd": "0000",
    "resultMsg": "SUCCESS",
    "transDt": "20230804",
    "transTm": "151438",
    "trxID": "IONPAYTEST01202308041514384711"
}
```

Request dan Response dari BE Kasir Pintar ke Nicepay : 
```
==============================================================================
~~~ REQUEST ~~~
POST  /nicepay/direct/v2/registration  HTTP/1.1
HOST   : dev.nicepay.co.id
HEADERS:
        Accept: application/json
        Content-Type: application/json
        User-Agent: go-resty/2.7.0 (https://github.com/go-resty/resty)
BODY   :
{
   "timeStamp": "20230804151436",
   "iMid": "IONPAYTEST",
   "payMethod": "01",
   "currency": "IDR",
   "amt": "100",
   "referenceNo": "ORDITM20230804151436",
   "goodsNm": "eska",
   "billingNm": "eskasop",
   "billingPhone": "02110680000",
   "billingEmail": "email@merchant.com",
   "billingAddr": "Jalan Bukit Berbunga 22",
   "billingCity": "Jakarta",
   "billingState": "DKI Jakarta",
   "billingPostCd": "12345",
   "billingCountry": "Indonesia",
   "deliveryNm": "dobleh@merchant.com",
   "deliveryPhone": "12345678",
   "deliveryAddr": "Jalan Bukit Berbunga 22",
   "deliveryCity": "Jakarta",
   "deliveryState": "DKI Jakarta",
   "deliveryPostCd": "12345",
   "deliveryCountry": "Indonesia",
   "dbProcessUrl": "https://ptsv2.com/t/test-nicepay-v2",
   "description": "Test Pembelian Barang",
   "merchantToken": "479df7c77ba780acc9b691a22869bd4fff7e2a2fd78f9ce81d91d53576fec2c9",
   "reqDomain": "eskaseptian.com",
   "cartData": "{\"count\":1,\"item\":[{\"img_url\":\"https:\/\/images.ctfassets.net\/od02wyo8cgm5\/14Njym0dRLAHaVJywF8WFL\/1910357dd0da0ae38b61bc8ad3db86e4\/cloudflyer_2-fw19-grey_lime-m-g1.png\",\"goods_name\":\"Shoe\",\"goods_detail\":\"Shoe\",\"goods_amt\":100]}",
   "instmntType": "2",
   "instmntMon": "1",
   "recurrOpt": "0"
}
------------------------------------------------------------------------------
~~~ RESPONSE ~~~
STATUS       : 200 200
PROTO        : HTTP/1.1
RECEIVED AT  : 2023-08-04T15:14:38.011849+07:00
TIME DURATION: 1.419427291s
HEADERS      :
        Access-Control-Allow-Origin: *
        Access-Control-Expose-Headers: Access-Control-Allow-Origin,Access-Control-Allow-Credentials
        Content-Length: 494
        Content-Type: application/json;charset=UTF-8
        Date: Fri, 04 Aug 2023 08:14:37 GMT
        Server: Apache
        X-Content-Type-Options: nosniff
BODY         :
{
   "resultCd": "0000",
   "resultMsg": "SUCCESS",
   "tXid": "IONPAYTEST01202308041514384711",
   "referenceNo": "ORDITM20230804151436",
   "payMethod": "01",
   "amt": "100",
   "transDt": "20230804",
   "transTm": "151438",
   "description": "Test Pembelian Barang",
   "bankCd": null,
   "vacctNo": null,
   "mitraCd": null,
   "payNo": null,
   "currency": null,
   "goodsNm": null,
   "billingNm": null,
   "vacctValidDt": null,
   "vacctValidTm": null,
   "payValidDt": null,
   "payValidTm": null,
   "requestURL": null,
   "paymentExpDt": null,
   "paymentExpTm": null,
   "qrContent": null,
   "qrUrl": null
}
==============================================================================

```

### Inq / Check Status (Before Payment)
Request dan Response dari FE (FrontEnd Kasir Pintar) ke BE( BackEnd Kasir Pintar) : \
Verb : ```GET```\
URL : ```localhost:8080/check-status```\
Request Body:
```
{
    "trxID":"IONPAYTEST01202308041514384711",
    "noRef":"ORDITM20230804151436",
    "amount":"100"
}
```
Untuk Response sudah di pharse dan dapat disesuaikan dengan kebutuhan: 
```
{
    "details": {
        "amount": "100",
        "billingNm": "eskasop",
        "currency": "IDR",
        "goodsNm": "eska",
        "instmntMon": "1",
        "instmntType": "2",
        "noRef": "ORDITM20230804151436",
        "payMethod": "01",
        "reqDt": "20230804",
        "reqTm": "151438",
        "status": "9",
        "trxID": "IONPAYTEST01202308041514384711"
    },
    "status_bayar": "N"
}
```
Request dan Response dari BE Kasir Pintar ke Nicepay : 
```
==============================================================================
~~~ REQUEST ~~~
POST  /nicepay/direct/v2/inquiry  HTTP/1.1
HOST   : dev.nicepay.co.id
HEADERS:
        Accept: application/json
        Content-Type: application/json
        User-Agent: go-resty/2.7.0 (https://github.com/go-resty/resty)
BODY   :
{
   "timeStamp": "20230804151700",
   "tXid": "IONPAYTEST01202308041514384711",
   "iMid": "IONPAYTEST",
   "referenceNo": "ORDITM20230804151436",
   "amt": "100",
   "merchantToken": "0850293ce1aa3d597341a6875589a7228a75722578c282080886ab2535fb8199"
}
------------------------------------------------------------------------------
~~~ RESPONSE ~~~
STATUS       : 200 200
PROTO        : HTTP/1.1
RECEIVED AT  : 2023-08-04T15:17:00.909491+07:00
TIME DURATION: 97.277292ms
HEADERS      :
        Access-Control-Allow-Origin: *
        Access-Control-Expose-Headers: Access-Control-Allow-Origin,Access-Control-Allow-Credentials
        Content-Length: 842
        Content-Type: application/json;charset=UTF-8
        Date: Fri, 04 Aug 2023 08:17:00 GMT
        Server: Apache
        X-Content-Type-Options: nosniff
BODY         :
{
   "tXid": "IONPAYTEST01202308041514384711",
   "iMid": "IONPAYTEST",
   "currency": "IDR",
   "amt": "100",
   "instmntMon": "1",
   "instmntType": "2",
   "referenceNo": "ORDITM20230804151436",
   "goodsNm": "eska",
   "payMethod": "01",
   "billingNm": "eskasop",
   "reqDt": "20230804",
   "reqTm": "151438",
   "status": "9",
   "resultCd": "0000",
   "resultMsg": "init",
   "cardNo": null,
   "preauthToken": null,
   "acquBankCd": null,
   "issuBankCd": null,
   "vacctValidDt": null,
   "vacctValidTm": null,
   "vacctNo": null,
   "bankCd": null,
   "payNo": null,
   "mitraCd": null,
   "receiptCode": null,
   "cancelAmt": null,
   "transDt": null,
   "transTm": null,
   "recurringToken": null,
   "ccTransType": null,
   "payValidDt": null,
   "payValidTm": null,
   "mRefNo": null,
   "acquStatus": null,
   "cardExpYymm": null,
   "acquBankNm": null,
   "issuBankNm": null,
   "depositDt": null,
   "depositTm": null,
   "paymentExpDt": null,
   "paymentExpTm": null,
   "paymentTrxSn": null,
   "cancelTrxSn": null,
   "userId": null,
   "shopId": null
}
==============================================================================

```

### Payment
Request dan Response dari FE (FrontEnd Kasir Pintar) ke BE( BackEnd Kasir Pintar) : \
Verb : ```POST```\
URL : ```localhost:8080/payment```\
Request Body:
```
{
    "trxID":"{{trxID}}",
    "noRef":"{{noRef}}",
    "amount":"{{amount}}",
    "CardNo":"4222222222226523",
    "CardExp":"2406",
    "CardCvv":"123",
    "CardHolderNm":"Ini CC buat Test"
}
```
Untuk Response sudah di pharse dalam bentuk JSON dan dapat disesuaikan dengan kebutuhan: 
```
{
    "details": {
        "acquBankCd": "BNIN",
        "amount": "100",
        "cardNo": "42222222****6523",
        "currency": "IDR",
        "issuBankCd": "OTHR",
        "noRef": "ORDITM20230804151436",
        "transDate": "20230804",
        "transTime": "151438",
        "trxID": "IONPAYTEST01202308041514384711"
    },
    "message": "SUCCESS",
    "statusCode": "0000"
}
```
Request dan Response dari BE Kasir Pintar ke Nicepay : 
```
==============================================================================
~~~ REQUEST ~~~
POST  /nicepay/direct/v2/payment  HTTP/1.1
HOST   : dev.nicepay.co.id
HEADERS:
        Content-Type: application/x-www-form-urlencoded
        User-Agent: go-resty/2.7.0 (https://github.com/go-resty/resty)
BODY   :
callBackUrl=http%3A%2F%2Fmerchant.com%2FcallbackUrl&cardCvv=123&cardExpYymm=2406&cardHolderNm=Ini+CC+buat+Test&cardNo=4222222222226523&merchantToken=3ff6c3f9149b7c6cf791dd25156c3b5fc28e2169048af0ed482d476d2ebb7c4b&tXid=IONPAYTEST01202308041514384711&timeStamp=20230804151846
------------------------------------------------------------------------------
~~~ RESPONSE ~~~
STATUS       : 200 200
PROTO        : HTTP/1.1
RECEIVED AT  : 2023-08-04T15:18:46.599545+07:00
TIME DURATION: 435.923125ms
HEADERS      :
        Access-Control-Allow-Origin: *
        Access-Control-Expose-Headers: Access-Control-Allow-Origin,Access-Control-Allow-Credentials
        Content-Language: en-US
        Content-Length: 3926
        Content-Type: text/html;charset=UTF-8
        Date: Fri, 04 Aug 2023 08:18:46 GMT
        Server: Apache
        Set-Cookie: JSESSIONID=5FDFA74DA8DF5D7492F2088905B4F42F.pg_was1; Path=/nicepay; Secure
        X-Content-Type-Options: nosniff
BODY         :
<!-- <!DOCTYPE html PUBLIC "-//W3C//DTD HTML 5.01 Transitional//EN" "http://www.w3.org/TR/html4/loose.dtd"> -->

<!DOCTYPE html>
<html>
<head>

<meta http-equiv="Content-Type" content="text/html; charset=UTF-8" />
<meta http-equiv="X-UA-Compatible" content="IE=edge,chrome=1" />

<script type="text/javascript" src="/nicepay/js/bootstrap.js"></script>
<link rel="stylesheet" type="text/css" href="/nicepay/css/bootstrap.css" />
<link rel="stylesheet" type="text/css" href="/nicepay/css/bootstrap_backup.css" />
<link rel="stylesheet" type="text/css" href="/nicepay/css/bootstrap.min.css" />
<link rel="stylesheet" type="text/css" href="/nicepay/css/form.css" />
<link rel="stylesheet" type="text/css" href="/nicepay/css/bootstrap-responsive.css" />
<link rel="stylesheet" type="text/css" href="/nicepay/css/basic.css" />

<link rel="shortcut icon" href="https://www.nicepay.co.id/favicon.ico" type="image/x-icon" />
<link rel="icon" href="https://www.nicepay.co.id/favicon.ico" type="image/x-icon" />

<script type="text/javascript" src="/nicepay/js/jquery.js"></script>
<script type="text/javascript" src="/nicepay/js/jquery.min.js"></script>
<script type="text/javascript" src="/nicepay/js/common.js"></script>


</head>

<body >
        










<html>
<head>
<script type = "text/javascript">
        function setAcsInfo(){
                if ('01' != '05') {
                        document.tranMgr.action = $("#callbackUrl").val();
                } else if ('01' == '05' && '' != null && '' == 'OVOE') {
                        document.tranMgr.action = $("#callbackUrl").val();
                }
                
                if (document.tranMgr.cardBrand.value == null || document.tranMgr.cardBrand.value == "")
                        document.tranMgr.cardBrand.setAttribute("disabled", true);
                
                document.tranMgr.submit();
        }

</script>
</head>
<style>
body {
    min-width: 100%;
    height:auto;
min-height: 500px;
overflow: none;
border: none;
background: url("/nicepay/images/rotate.gif") no-repeat center;
}
</style>
<body onLoad="javascript:setAcsInfo();">

        
        
                <form name="tranMgr" method="post" action="">
                        <input type="hidden" id="callbackUrl"  value="http://merchant.com/callbackUrl">
                        <input type="hidden" name="resultCd"  value="0000">
                        <input type="hidden" name="resultMsg" value="SUCCESS">
                        <input type="hidden" name="tXid" value="IONPAYTEST01202308041514384711">
                        <input type="hidden" name="referenceNo" value="ORDITM20230804151436">
                        <input type="hidden" name="payMethod" value="01">
                        <input type="hidden" name="amt" value="100">
                        <input type="hidden" name="transDt" value="20230804">
                        <input type="hidden" name="transTm" value="151438">
                        <input type="hidden" name="description" value="Test Pembelian Barang">
                        <input type="hidden" name="authNo" value="384711">
                        <input type="hidden" name="issuBankCd" value="OTHR">
                        <input type="hidden" name="acquBankCd" value="BNIN">
                        <input type="hidden" name="cardNo" value="42222222****6523">
                        <input type="hidden" name="receiptCode" value="">
                        <input type="hidden" name="mitraCd" value="">
                        <input type="hidden" name="recurringToken" value="">
                        <input type="hidden" name="preauthToken" value="">
                        
                        <input type="hidden" name="currency" value="IDR">
                        <input type="hidden" name="goodsNm" value="eska">
                        <input type="hidden" name="billingNm" value="eskasop">
                        <input type="hidden" name="ccTransType" value="1">
                        <input type="hidden" name="mRefNo" value="">
                        
                        <input type="hidden" name="instmntType" value="2">
                        <input type="hidden" name="instmntMon" value="1">
                        
                        <input type="hidden" name="cardExpYymm" value="2406">
                        
                        <input type="hidden" name="issuBankNm" value="">
                        <input type="hidden" name="acquBankNm" value="BNI">
                        
                        <input type="hidden" name="timeStamp" value="20230804151846">
                        <input type="hidden" name="merchantToken" value="3ff6c3f9149b7c6cf791dd25156c3b5fc28e2169048af0ed482d476d2ebb7c4b">
                        <input type="hidden" name="cardBrand" value="">
                        
                        
                        
                </form>
        

        
</body>
</html>
</body>

</html>
==============================================================================

```


### Inq / Check status after Payment
Request dan Response dari FE (FrontEnd Kasir Pintar) ke BE( BackEnd Kasir Pintar) : \
Verb : ```GET```\
URL : ```localhost:8080/check-status```\
Request Body:
```
{
    "trxID":"IONPAYTEST01202308041514384711",
    "noRef":"ORDITM20230804151436",
    "amount":"100"
}
```
Untuk Response sudah di pharse dan dapat disesuaikan dengan kebutuhan: 
```
{
    "details": {
        "acquBankCd": "BNIN",
        "acquBankNm": "BNI",
        "acquStatus": "10",
        "amount": "100",
        "authNo": "384711",
        "billingNm": "eskasop",
        "cardExpYymm": "2406",
        "cardNo": "42222222****6523",
        "ccTransType": "1",
        "currency": "IDR",
        "goodsNm": "eska",
        "instmntMon": "1",
        "instmntType": "2",
        "issuBankCd": "OTHR",
        "issuBankNm": "OTHER",
        "noRef": "ORDITM20230804151436",
        "payMethod": "01",
        "reqDt": "20230804",
        "reqTm": "151438",
        "status": "0",
        "transDt": "20230804",
        "transTm": "151438",
        "trxID": "IONPAYTEST01202308041514384711"
    },
    "status_bayar": "Y"
}
```
Request dan Response dari BE Kasir Pintar ke Nicepay : 
```
==============================================================================
~~~ REQUEST ~~~
POST  /nicepay/direct/v2/inquiry  HTTP/1.1
HOST   : dev.nicepay.co.id
HEADERS:
        Accept: application/json
        Content-Type: application/json
        User-Agent: go-resty/2.7.0 (https://github.com/go-resty/resty)
BODY   :
{
   "timeStamp": "20230804152130",
   "tXid": "IONPAYTEST01202308041514384711",
   "iMid": "IONPAYTEST",
   "referenceNo": "ORDITM20230804151436",
   "amt": "100",
   "merchantToken": "a2e09f9c3733f61cb506a460b81f49a7b94a1b30358d91f1bb4e2aa5a02a89f4"
}
------------------------------------------------------------------------------
~~~ RESPONSE ~~~
STATUS       : 200 200
PROTO        : HTTP/1.1
RECEIVED AT  : 2023-08-04T15:21:31.571734+07:00
TIME DURATION: 1.329713167s
HEADERS      :
        Access-Control-Allow-Origin: *
        Access-Control-Expose-Headers: Access-Control-Allow-Origin,Access-Control-Allow-Credentials
        Content-Length: 893
        Content-Type: application/json;charset=UTF-8
        Date: Fri, 04 Aug 2023 08:21:31 GMT
        Server: Apache
        X-Content-Type-Options: nosniff
BODY         :
{
   "tXid": "IONPAYTEST01202308041514384711",
   "iMid": "IONPAYTEST",
   "currency": "IDR",
   "amt": "100",
   "instmntMon": "1",
   "instmntType": "2",
   "referenceNo": "ORDITM20230804151436",
   "goodsNm": "eska",
   "payMethod": "01",
   "billingNm": "eskasop",
   "reqDt": "20230804",
   "reqTm": "151438",
   "status": "0",
   "resultCd": "0000",
   "resultMsg": "paid",
   "cardNo": "42222222****6523",
   "preauthToken": null,
   "acquBankCd": "BNIN",
   "issuBankCd": "OTHR",
   "vacctValidDt": null,
   "vacctValidTm": null,
   "vacctNo": null,
   "bankCd": null,
   "payNo": null,
   "mitraCd": null,
   "receiptCode": null,
   "cancelAmt": null,
   "transDt": "20230804",
   "transTm": "151438",
   "recurringToken": null,
   "ccTransType": "1",
   "payValidDt": null,
   "payValidTm": null,
   "mRefNo": null,
   "acquStatus": "10",
   "cardExpYymm": "2406",
   "acquBankNm": "BNI",
   "issuBankNm": "OTHER",
   "depositDt": null,
   "depositTm": null,
   "paymentExpDt": null,
   "paymentExpTm": null,
   "paymentTrxSn": null,
   "cancelTrxSn": null,
   "userId": null,
   "shopId": null,
   "authNo": "384711"
}
==============================================================================

```