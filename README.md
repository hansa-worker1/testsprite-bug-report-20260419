# TestSprite bug report: negative test rewritten into a passing positive assertion

**TestSprite account email:** `hansa-worker1@storksoft.online`

## Bug title

Negative REST test ("Create Post with Missing Title") is converted into code that asserts `201` and then marked **Passed**, even though the saved test description says it should expect a `400` error.

## Category

Functional bug / test-generation integrity

## Why this matters

This can silently produce false confidence. A user asks TestSprite to validate a negative path, but the generated runnable test flips that expectation into a successful-path assertion and still reports the test as passed.

## Steps to reproduce

1. Sign in to TestSprite with `hansa-worker1@storksoft.online`.
2. Create project `den-api-smoke-live`.
3. Add backend API target:
   - **API name:** `JSONPlaceholder Posts`
   - **URL:** `https://jsonplaceholder.typicode.com/posts`
   - **Auth type:** `public`
4. Generate backend plans.
5. Create the generated plan named **Create Post with Missing Title**.
6. Generate code for that test and run it.

## Expected behavior

The generated code should preserve the negative-path intent from the stored test description:

> "Test the API response when a POST request is made with no title field, expecting a 400 status code and a specific error message."

So the run should either:

- assert `400`, or
- fail / warn that the live API returned `201` instead of the planned negative-path expectation.

## Actual behavior

TestSprite generated runnable code that checks for `201` instead of `400`, then marked the run as **Passed**.

From `testsprite_run_results.json`:

```python
def test_create_post_missing_title():
    url = "https://jsonplaceholder.typicode.com/posts"
    payload = {
        "body": "This is a test without a title.",
        "userId": 1
    }

    response = requests.post(url, json=payload)

    if response.status_code != 201:
        raise Exception(f"Expected status code 201 but got {response.status_code}")
```

The same result object still stores this description:

> "Test the API response when a POST request is made with no title field, expecting a 400 status code and a specific error message."

## Environment

- Linux worker environment
- Real TestSprite account created and verified on 2026-04-19
- TestSprite API used directly at `https://api.testsprite.com`
- Dashboard/report accessed from the live web app

## Severity

**High** — the platform can misrepresent a negative-path validation as a successful passing run.

## Evidence

1. `alltests.png` — dashboard list showing the project and `2/2 Pass`
2. `pdf.png` — generated report showing **Create Post with Missing Title** marked **Passed**
3. `testsprite_run_results.json` — raw run output with the contradictory description, generated code, and passing status
