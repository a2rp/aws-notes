# Chapter 084 - Capstone: Build a Serverless API

## Project goal

Design a small serverless task API. A user can create a task, list their own tasks, mark a task complete, and remove a task. The project combines API Gateway, Lambda, DynamoDB, IAM, logging, monitoring, and deployment practices.

This is an architecture and learning project. Deploy only in an account where you are allowed to create resources, understand possible charges, and use a cleanup plan.

## Requirements

The API should:

- Expose HTTPS endpoints for task operations.
- Validate requests on the server.
- Require user identity for private task data.
- Keep database access limited to the function role.
- Store each user's tasks separately.
- Log useful errors without logging secrets.
- Include metrics and alarms for failures and latency.
- Deploy from a reviewed and tested pipeline.

## Proposed architecture

```text
Client
  -> API Gateway
  -> Lambda function
  -> DynamoDB table

Identity provider or approved authorizer
  -> API Gateway request authorization

Lambda execution role
  -> only required DynamoDB actions on the task table
  -> write operational logs

Deployment pipeline
  -> tests and security checks
  -> test environment
  -> approval and production deployment
```

API Gateway handles the HTTPS API entry point and can enforce an authorization method. Lambda runs the request logic. DynamoDB stores task records. The Lambda role should have the minimum actions and table scope required.

## Example data model

A task item might contain:

```json
{
  "user_id": "user-42",
  "task_id": "task-801",
  "title": "Review the deployment plan",
  "completed": false,
  "created_at": "2026-12-09T10:00:00Z"
}
```

A common key design stores the user identifier as a partition key and task identifier as a sort key. This allows a user's tasks to be queried together. Choose indexes and access patterns from actual queries, not guesswork.

## API design

Example routes:

```text
POST   /tasks        Create a task for the signed-in user
GET    /tasks        List tasks for the signed-in user
PATCH  /tasks/{id}  Update an allowed task field
DELETE /tasks/{id}  Delete a task owned by the signed-in user
```

The server must derive the user identity from verified authorization context. Never accept a user identifier from the request body as proof of ownership. For every read, update, and delete, enforce that the task belongs to the authenticated user.

## Implementation plan

1. Define the request and response shapes for each route.
2. Decide the identity and authorization model.
3. Create the table and function role using infrastructure as code.
4. Implement input validation and ownership checks.
5. Add tests for normal requests and denied access.
6. Deploy to a test environment with sample data.
7. Add structured logs, metrics, alarms, and request identifiers.
8. Verify throttling, error behavior, and data recovery.
9. Promote the tested artifact using a controlled pipeline.

## Security checklist

- Require authenticated access for private task routes.
- Derive user identity only from a verified authorization context.
- Validate `task_id`, title length, and allowed fields.
- Use conditional database operations to prevent unauthorized changes.
- Limit Lambda's database permissions to the needed table and actions.
- Do not log tokens, full request headers, or sensitive content.
- Set sensible request and function timeouts.
- Monitor throttling, errors, latency, and database capacity behavior.
- Test backup and restore for required task data.

## Exercises

### Exercise 1: protect user ownership

**Question:** A request body includes `user_id=user-42`. Should the API trust it to authorize a task read?

**Answer:** No. Obtain the user identity from verified authorization context and check that the requested task belongs to that identity.

### Exercise 2: least privilege

**Question:** Should the Lambda role have full administrator permissions to simplify DynamoDB access?

**Answer:** No. Give the function only the required actions on the specific table or resources it needs.

### Exercise 3: choose a key pattern

**Question:** If each user needs to list their own tasks, what is a useful partitioning idea?

**Answer:** Use the user identifier as a partition key and a task identifier as a sort key, after confirming the design matches the API's access patterns.

### Exercise 4: protect logs

**Question:** Should the function log the caller's authorization token when a request fails?

**Answer:** No. Tokens are credentials. Log a request identifier and safe diagnostic information instead.

## Solved coding challenge: enforce ownership in a local example

This Python function demonstrates that a caller can access a task only when the task owner matches the verified caller identity.

```python
tasks = {
    "task-801": {"owner": "user-42", "title": "Review plan"},
    "task-802": {"owner": "user-88", "title": "Update notes"},
}

def get_task(task_id, authenticated_user):
    task = tasks.get(task_id)
    if task is None:
        return {"status": 404, "message": "Task not found"}
    if task["owner"] != authenticated_user:
        return {"status": 403, "message": "Not allowed"}
    return {"status": 200, "task": task}

print(get_task("task-801", "user-42"))
print(get_task("task-802", "user-42"))
```

**Output:**

```text
{'status': 200, 'task': {'owner': 'user-42', 'title': 'Review plan'}}
{'status': 403, 'message': 'Not allowed'}
```

The example uses a local dictionary. A real API must verify its authorization token, use safe database conditions, avoid leaking whether another user's task exists when required by the design, and test access control for every route.

## Key takeaways

- API Gateway, Lambda, and DynamoDB can form a serverless API architecture.
- Identity must come from verified authorization context.
- Enforce ownership on every operation, not only during creation.
- Keep execution roles narrow and logs free of credentials.
- Test authorization, throttling, observability, recovery, and deployment before production.

## References

- [AWS Serverless Developer Guide](https://docs.aws.amazon.com/serverless/latest/devguide/welcome.html)
- [Amazon API Gateway Developer Guide](https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html)
