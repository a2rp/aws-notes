# Chapter 083 - Capstone: Build a Secure Web Application

## Project goal

Design a small web application on AWS that lets users browse a catalog and submit an order. This capstone brings together identity, networking, compute, storage, databases, monitoring, security, and deployment practices from earlier chapters.

The goal is to produce a clear architecture and implementation plan. Keep practice resources in a dedicated account or environment, estimate cost before deployment, and clean up resources only after preserving anything you need.

## Requirements

The sample application should:

- Serve a public catalog page over HTTPS.
- Allow authorized users to submit an order.
- Keep the database inaccessible from the public internet.
- Store application credentials outside source code.
- Record enough logs and metrics to investigate failures.
- Use backups and a tested recovery process.
- Deploy changes through a repeatable pipeline.

## Proposed architecture

```text
Browser
  -> Route 53 DNS
  -> CloudFront distribution with TLS certificate
  -> Application Load Balancer
  -> Application instances across multiple Availability Zones
  -> Private database in private subnets

Application instances
  -> IAM workload role
  -> Secrets Manager for database secret
  -> CloudWatch metrics and logs

Build pipeline
  -> Build and test
  -> Deploy to test environment
  -> Approval
  -> Production rollout
```

This is one possible design. A smaller application could use managed or serverless components. Choose based on traffic, team skills, availability needs, and cost.

## Design decisions explained

### Public entry point

The browser reaches the application through controlled public services. The database remains private. Security groups allow only the required traffic between layers. An application firewall can add request filtering, but application authentication and authorization are still required.

### Identity and secrets

The application uses a workload role with only the permissions it needs. A secret is retrieved through an approved secrets service. No long-lived access key or database password is committed to source control.

### Data protection

The database uses encryption, restricted network access, and backups. Define retention and recovery objectives. Test restoring a backup and verify that the application can use the restored database.

### Observability

Collect request count, error rate, latency, and useful application logs. Add alarms with named owners and actionable instructions. Use tracing if requests cross multiple services and the team needs a request-level path.

### Delivery

The pipeline runs tests, creates a versioned artifact, deploys to a test environment, and requires review before production. Use a gradual rollout when possible, monitor the result, and keep a tested rollback plan.

## Suggested implementation sequence

1. Write a simple application with a catalog route and an order route.
2. Define expected users, order data, and access rules.
3. Draw the network and identity boundaries before creating resources.
4. Define infrastructure as code and review the generated change set.
5. Deploy a non-production version with test data.
6. Add HTTPS, authentication, database access, and secret retrieval.
7. Add metrics, structured logs, alarms, and a runbook.
8. Test access denial, invalid input, database unavailability, and restore procedures.
9. Estimate cost and set a budget alert.
10. Promote using a reviewed deployment process.

## Example request validation

Validate user input on the server even if the browser also checks it. For example, an order endpoint should verify that the product exists, the quantity is within an allowed range, and the user is permitted to place the order. Never trust a price sent by the browser; calculate it from trusted server-side data.

A simplified validation rule might be:

```text
quantity must be an integer from 1 through 20
product_id must exist in the catalog
user must be authenticated
price is loaded from the server's catalog record
```

## Testing checklist

- Anonymous users can view only public catalog information.
- Unauthorized users cannot read another user's order.
- Invalid or oversized inputs are rejected safely.
- Database connections are possible only from the application layer.
- Secrets do not appear in source, logs, or error responses.
- HTTPS is used for public traffic.
- Logs include a request identifier but exclude credentials and sensitive fields.
- Alerts reach the responsible owner.
- A backup restore has been tested.
- A deployment can be stopped or rolled back.

## Exercises

### Exercise 1: identify the exposed component

**Question:** Which component should accept public browser traffic: the database or the application entry point?

**Answer:** The application entry point. Keep the database private and allow only required traffic from the application layer.

### Exercise 2: protect a database password

**Question:** Where should the application obtain its database credential?

**Answer:** From a managed secret store using its workload role, with narrowly scoped access. Do not commit the password or put it in a public configuration file.

### Exercise 3: select a release check

**Question:** Name two signals to monitor during a gradual rollout.

**Answer:** Error rate and latency are useful user-facing signals. Request volume, health checks, and dependency errors may provide additional context.

### Exercise 4: find a trust issue

**Question:** The browser sends a product ID, quantity, and price. Should the server accept the price as authoritative?

**Answer:** No. The server should look up the trusted price for the product and calculate the order amount itself.

## Solved coding challenge: validate an order safely

This local Python example validates product and quantity, then calculates the amount using the server-side catalog price.

```python
catalog = {
    "book-1": {"name": "Cloud Basics", "price": 12.50},
    "mug-1": {"name": "Study Mug", "price": 8.00},
}

def create_order(product_id, quantity):
    if product_id not in catalog:
        return {"ok": False, "error": "Unknown product"}
    if not isinstance(quantity, int) or not 1 <= quantity <= 20:
        return {"ok": False, "error": "Quantity must be 1 to 20"}

    product = catalog[product_id]
    return {
        "ok": True,
        "product": product["name"],
        "quantity": quantity,
        "total": round(product["price"] * quantity, 2),
    }

print(create_order("book-1", 2))
print(create_order("mug-1", 0))
```

**Output:**

```text
{'ok': True, 'product': 'Cloud Basics', 'quantity': 2, 'total': 25.0}
{'ok': False, 'error': 'Quantity must be 1 to 20'}
```

The server uses its own catalog price and rejects invalid quantities. A real order service also needs authentication, authorization, input normalization, idempotency, transactional data handling, and safe error handling.

## Key takeaways

- Keep public entry points separate from private data layers.
- Use workload roles and managed secrets rather than hard-coded credentials.
- Combine validation, authorization, encryption, backups, and monitoring.
- Automate tests and deployment, with a controlled production rollout.
- Cost, recovery, and security decisions are part of application design.

## References

- [AWS Architecture Center](https://aws.amazon.com/architecture/)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/)
