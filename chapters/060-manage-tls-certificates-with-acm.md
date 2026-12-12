# Chapter 060 - Manage TLS Certificates with ACM

## What a TLS certificate does

A TLS certificate helps a client verify the identity of a service and establish an encrypted connection. A certificate contains a public key and identity information. The service uses a matching private key during the secure handshake. Protect private keys carefully.

AWS Certificate Manager (ACM) can provision and manage certificates for supported AWS integrations. It can simplify certificate issuance, deployment, and renewal, but you still need to validate domain ownership, attach the certificate to the correct resource, and monitor its status.

## Public certificate validation

For public certificates, ACM requires proof that you control the requested domain. DNS validation uses a CNAME record provided by ACM. Keep that validation record in public DNS so ACM can renew eligible DNS-validated certificates automatically while they remain in use.

Email validation is being deprecated during 2027 for new public certificates and renewals, so DNS validation is the preferred learning path for new setups.

## Certificate Region matters

Certificates for regional services such as an Application Load Balancer are generally requested in the same Region as the service. CloudFront requires an ACM certificate in `us-east-1`, even when the distribution serves users worldwide.

A certificate requested in the wrong Region may not appear in the service's selection list. Check the resource's Region requirements before requesting the certificate.

## Attach a certificate and require HTTPS

A common web flow is:

1. Request a certificate for the domain.
2. Add the validation record to DNS.
3. Wait until the certificate is issued.
4. Attach it to a load balancer, CloudFront distribution, or supported API endpoint.
5. Configure listeners and policies to use HTTPS.
6. Redirect HTTP to HTTPS where appropriate.
7. Verify the full connection path, including origin traffic.

For a CloudFront distribution with a private S3 origin, viewer HTTPS and origin access protection are separate configuration concerns. Keep the bucket private and use the appropriate origin access control.

## Example: certificate inventory

~~~text
Domain:       app.example.test
Validation:   DNS record remains in place
Region:       same as regional load balancer
Attached to:  HTTPS listener
Renewal:      monitored and tested
~~~

The domain is illustrative. Only request certificates for names you are authorized to manage.

## Exercises with answers

### 1. What does TLS help a browser verify?

**Answer:** The service identity represented by the certificate, while also helping establish an encrypted connection.

### 2. Why keep the ACM DNS validation record in place?

**Answer:** It proves domain control and supports automated renewal for eligible DNS-validated certificates.

### 3. In which Region must an ACM certificate for CloudFront be requested?

**Answer:** `us-east-1`.

### 4. Does attaching a certificate automatically make every connection path encrypted?

**Answer:** No. Configure viewer-to-service and service-to-origin paths separately as required.

## Solved coding challenge: check certificate deployment plan

Write a small helper that checks whether a CloudFront certificate is requested in the required Region and attached to a distribution.

~~~python
def cloudfront_certificate_ready(region, attached):
    return region == "us-east-1" and attached

print(cloudfront_certificate_ready("us-east-1", True))
print(cloudfront_certificate_ready("ap-south-1", True))
~~~

**Expected output:**

~~~text
True
False
~~~

The function checks two simple conditions. A real readiness check should also verify domain names, validation status, certificate algorithm, expiry, deployment status, and HTTPS behavior.

## Key takeaways

ACM can manage certificates for supported AWS services. Use DNS validation, preserve the validation record, request the certificate in the correct Region, and configure HTTPS across the complete path.

## References

- [What is AWS Certificate Manager?](https://docs.aws.amazon.com/acm/latest/userguide/acm-overview.html)
- [Request a public certificate](https://docs.aws.amazon.com/acm/latest/userguide/gs-acm-request-public.html)
