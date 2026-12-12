# Chapter 031 - Deploy a Web App on EC2

## Understand the request path

A basic web application on EC2 might use this path:

~~~text
Browser -> DNS name -> load balancer or public instance -> web server -> application
~~~

For a learning demo, one instance can help explain the parts. A production service should consider a load balancer, multiple AZs, private application instances, managed storage, backups, monitoring, and secure deployment practices.

## Prepare the application

A simple static page can be served by a web server such as Nginx or Apache. A dynamic application also needs a runtime, configuration, and possibly a database. Keep code, configuration, and secrets separate. Store passwords and tokens using an approved secrets service rather than putting them in source files or an image.

Example project layout:

~~~text
bookclub-site/
  index.html
  styles.css
  app/
  deployment-notes.md
~~~

## Deployment sequence

1. Build and test the page or application locally.
2. Choose an approved machine image and instance size.
3. Place the instance in a planned subnet.
4. Attach a narrow security group rule, such as HTTPS from the intended source.
5. Use an instance role for the AWS access the app actually needs.
6. Install the web server and deploy tested application files.
7. Configure the web server to start after reboot.
8. Verify the health endpoint and logs.
9. Check the page from an authorized client.
10. Record the resource identifiers and clean up the demo when finished.

A public instance may incur compute, storage, and public IPv4 charges. Review current pricing and stop or remove temporary resources according to their data-retention settings.

## Example: simple HTML homepage

~~~html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Book Club</title>
</head>
<body>
  <main>
    <h1>Welcome to the Book Club</h1>
    <p>Share a book you enjoyed and see what the group is reading.</p>
  </main>
</body>
</html>
~~~

The web server needs to return this file for the requested route. A page that loads locally may still fail on EC2 because of missing routes, security rules, server configuration, or file permissions.

## Troubleshooting checklist

- Confirm the instance and web service are running.
- Check the application and web-server logs.
- Confirm the listener port and security group source.
- Verify route-table and address settings.
- Test locally on the instance, then from the authorized network.
- Check health-check path and expected response code.
- Confirm the application can reach its dependencies.

Do not open all inbound ports as a shortcut. Change one control at a time and document the result.

## Exercises with answers

### 1. What is the purpose of a security group in this deployment?

**Answer:** It controls allowed network traffic to the instance or load balancer. It should allow only the required ports from intended sources.

### 2. Why should an application not store database passwords directly in its source code?

**Answer:** Source files can be copied or committed. Use a managed secret mechanism and a role with narrowly scoped access.

### 3. A page works on the instance but not from a browser. Name three checks.

**Answer:** Check the web-server listener, subnet route and public addressing, and security group or network ACL rules. Also check DNS and host firewall settings.

### 4. Why is one instance not enough for a highly available production design?

**Answer:** It creates a single point of failure and may be limited by one AZ, instance health, or maintenance events.

## Solved coding challenge: build a safe status page

Create a tiny status-page generator that accepts a service name and health state, escaping neither value because the exercise uses fixed trusted values. A real web application must escape user-controlled content.

~~~python
def status_html(service, healthy):
    state = "Available" if healthy else "Under maintenance"
    return f"<h1>{service}</h1><p>Status: {state}</p>"

print(status_html("Book Club", True))
~~~

**Expected output:**

~~~html
<h1>Book Club</h1><p>Status: Available</p>
~~~

The function builds a simple HTML fragment. For a real web application, use a template engine with output escaping, validate inputs, and avoid placing sensitive operational details on a public status page.

## Key takeaways

A web deployment combines application files, a server, network paths, identity, and operations. Test locally, deploy with restricted access, check logs and health, and plan resilience and cleanup before relying on the service.

## References

- [Amazon EC2 getting started](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html)
- [Amazon EC2 user guide](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html)
