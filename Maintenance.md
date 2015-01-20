# Maintenance
- 1. Introduction
- 2. Understanding ActiveMerchant
- 3. Tests
  - 3.1 Remote Tests
  - 3.2 Unit Tests
- 4. Debug

## 1. Introduction
  I've generated the gateway skeleton using a specific command for those who want to contribute to the gem:
```
$ script/generate gateway mondido
      create  lib/active_merchant/billing/gateways/mondido.rb
      create  test/unit/gateways/mondido_test.rb
      create  test/remote/gateways/remote_mondido_test.rb
```

## 2. Understanding ActiveMerchant
  It's not hard to understand about this gem, but took me some time. Here's what I've learned:

* The [ActiveMerchant Wiki](https://github.com/Shopify/active_merchant/wiki/Contributing) is your friend. It's short but very helpful
* The maintainers of this gem want you to base your params on the other gateways to facilitate the switch between payment gateways.
* The classes of which you inherit from have some commented documented that may help.
* In summary, every gateway need to implement almost all the following methods:
  * ***Authorize(money, creditcard, options = {}) (note US spelling)***  
  Validate the credit card and reserve the money for later collection

  * ***Capture(money, authorization, options = {})***  
  References a previous “Authorize” and requests that the money be drawn down. It’s good practice (required) in many juristictions not to take a payment from a customer until the goods are shipped

  * ***Purchase(money, creditcard, options = {})***  
  This is combined Authorize and Capture in one transaction. Sometimes we just want to take a payment!

  * ***Credit(money, identification, options = {}) [Actual name: Refund]***  
  Refund money to a card. This may need to be specifically enabled on your account and may not be supported by all gateways

  * ***Void(identification, options = {})***  
  Entirely void a transaction.

## 3. Tests
- **3.1 Remote Tests**
  - "(...) These use real test accounts, if available, and communicate with the test servers of the payments gateway. These are critical to having confidence in the implementation of the gateway. If the gateway doesn’t have a global public test account then you should remove your private test account credentials from the file before submitting your patch. We highly discourage submitting patches that don’t include these remote tests." ActiveMerchant Wiki
  - See the [Test Coverage](https://github.com/anderson-mondido/active-merchant-mondido/wiki/Test-Coverage)
  - Note: to run these tests, you need to configure your credentials in `test/fixtures.yml` and the setup script will find a stored card, a customer and a plan to use during the tests. If the setup don't find any of these, it will create.
  - `bundle exec rake test:remote TEST=test/remote/gateways/remote_mondido_test.rb`  
- **3.2 Unit Tests**
  - Purpose: "(...) test the normal functionality of the gateway, and use [Mocha](http://gofreerange.com/mocha/docs/) to stub out any communications with live servers." ActiveMerchant Wiki
  - `bundle exec rake test:units TEST=test/unit/gateways/mondido_test.rb`

## 4. Debug
In order to see the requests and responses, I've tried the following code as the default unit test file oriented:  
`DEBUG_ACTIVE_MERCHANT=true ruby -Itest test/remote/gateways/remote_mondido_test.rb -n test_successful purchase`  
But it didn't work, so I set up my own debugging code. There may be a better way, but it worked very good:

```ruby
# Right after "# Request Object" in api_request()
# Purpose: Disable GZIP compression to show ASCII chars on response
# and display the request/response in the terminal
request = eval "Net::HTTP::#{method.capitalize}.new(uri.request_uri, {'Accept-Encoding' => 'identity'})"
http.set_debug_output($stdout)
```