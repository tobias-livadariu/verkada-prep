# Python for AWS-backed services

Review Python primarily so you can read adjacent services, follow an event from its entrypoint to a decision, and test a change. Grace described AWS-hosted Python and said the team does not use Flask. The example below uses an AWS Lambda-style handler to teach the handoff. The exact team runtime remains open.

## Read the service from the outside in

- **Data.** Learn dicts, lists, comprehensions, dataclasses, and type annotations. Type annotations help static checking and documentation. Validate real JSON at the boundary.
- **Functions.** Separate event parsing, application logic, and clients for external systems. The application logic should accept plain Python values so a test can invoke it directly.
- **Errors.** Catch exceptions at boundaries where you can recover or translate them. Let operational errors surface to the service's error handling and use `raise ... from exc` when adding context.
- **Async.** An `async def` function runs as a coroutine when awaited or scheduled. Blocking call sites block the event loop. Learn task cancellation and timeouts before using concurrent I/O.
- **Environment.** Use a virtual environment for practice and learn how dependencies and runtime versions are pinned in the project you join. [Python tutorial](https://docs.python.org/3/tutorial/) · [asyncio tasks](https://docs.python.org/3/library/asyncio-task.html)

## Exercise: route an event into a function

```python
def decide(purpose: str) -> str:
    if purpose == "contractor":
        return "pending_review"
    if purpose == "delivery":
        return "approved"
    raise ValueError("unknown purpose")


def lambda_handler(event: dict, context: object) -> dict:
    purpose = event.get("purpose")
    if not isinstance(purpose, str):
        return {"error": "purpose required"}

    try:
        return {"state": decide(purpose)}
    except ValueError:
        return {"error": "unknown purpose"}
```

This example accepts a direct Lambda invocation event. With an API Gateway integration you would adapt its incoming event shape and return the appropriate HTTP response. With queue events, learn the retry and partial failure semantics for that source before treating an error as handled. [Python Lambda handlers](https://docs.aws.amazon.com/lambda/latest/dg/python-handler.html)

Test a missing, non-string, unknown, and valid purpose. Add a fake notification dependency and verify that replaying the same event does not lead to a duplicate delivery. Read the [AWS](../aws/README.md) and [microservices](../microservices/README.md) guides for deployment and retries.
