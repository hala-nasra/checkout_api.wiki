<p style="font-size: 40px;
    font-weight: 600;color:#0c1142">Checkout.com API Reference
</p>
<span>Download OpenAPI specification:</span><button style="background:#0c1142;border-radius: 4px;
    padding: 4px 12px;
    text-align: center;color:#ffffc8">download</button>

<p style="font-size: 24px;
    font-weight: 600;color:#0c1142">Get started</p>
Checkout.com provides a collection of APIs that enable you to process and manage payments. Our APIs accept and return JSON in the HTTP body, and return standard HTTP response codes. You can consume the APIs directly using your favorite HTTP/REST library or make use of one of our SDKs. We have a testing environment called sandbox, which you can sign up for to test API calls without affecting live data.

Base URLs
<p>Use the following base URLs when making requests to the APIs:

</p>
<table>
<thead>
<tr>
<th>Environment</th>
<th>Base URL</th>
</tr>
</thead>
<tbody><tr>
<td>Sandbox</td>
<td><a href="https://api.sandbox.checkout.com/">https://api.sandbox.checkout.com/</a></td>
</tr>
<tr>
<td>Production</td>
<td><a href="https://api.checkout.com/">https://api.checkout.com/</a></td>
</tr>
</tbody></table>
<h3>Looking for more guidance?</h3>
<p>Depending on what integration you need, we've provided <a href="#0">guides to get you set up</a>.
###&nbsp;Not using APIs?
We've partnered with many popular <a href="#0">e-commerce platforms</a> so you can get up and running quickly, processing online payments with one of our e-commerce plugins.</p>
<p  style="font-size: 40px !important;
    font-weight: 600;color:#0c1142">Authentication</p>
<p style="color:#242955;font-size: 14px;
    line-height: 24px;">When you sign up for an account, you are given a secret and public API key pair. You authenticate with our API by providing the appropriate key in the request Authorization header.
Never share your secret keys. Keep them guarded and secure.</p>
<p  style="font-size: 24px;
    font-weight: 600;color:#0c1142">ApiPublicKey</p>
<p style="color:#242955;font-size: 14px;
    line-height: 24px;">Unless explicitly stated, all endpoints require authentication using your secret key.  Public keys should only be used in JavaScript or native applications. </p>
<p style="font-size: 18px !important;
    line-height: 24px !important;
    font-weight: 400 !important;color:#0c1142">Where to find your keys?
</p>
<p style="color:#242955;font-size: 14px;
    line-height: 24px;">You can find your API keys, and generate new ones, in your <a href="https://hub.checkout.com/login" target="blank">Hub account</a>.</p>

 <p style="color:#242955;font-size:14px;font-weight:bold">Format</p>
<ul>
<li>Sandbox <code>pk_test_xxxxxxxxxxxxxxxxxxxxxxxxxx</code></li>
<li>Production <code>pk_xxxxxxxxxxxxxxxxxxxxxxxxxx</code></li>
</ul>
<table class="security-details"><tbody><tr><th> Security Scheme Type </th><td> API Key </td></tr><tr><th> Header parameter name:</th><td> Authorization </td></tr></tbody></table>
<p style="font-weight:600;color:#0c1142;font-size:40px">Payments</p>
<p>Process and manage payments from a variety of sources and to various destinations all within one integration.</p>
<p style="font-weight:600;color:#0c1142;font-size:24px">Request a payment or payout</p>
<div class="sc-iJCRrE sc-cBoqAE eRyRGP kbEHtV redoc-markdown "><p>To accept payments from <a href="https://www.checkout.com/docs/payments/payment-methods/cards" target="blank">cards</a>, <a href="https://www.checkout.com/docs/payments/payment-methods/wallets" target="blank">digital wallets</a> and many <a href="https://www.checkout.com/docs/payments/payment-methods" target="blank">alternative payment methods</a>, specify the <code>source.type</code> field, along with the source-specific data.</p>
<p>To <a href="#0" target="blank">pay out to a card</a>, specify the destination of your payout using the <code>destination.type</code> field, along with the destination-specific data.</p>
<p>To verify the success of the payment, check the <code>approved</code> field in the response.</p>
</div>
[GitHub]
<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.6.0/jquery.min.js"></script>
<script>
$(document).ready(function(){
  $("button").click(function(){
    $("p").css("background-color", "yellow");
  });
});
</script>