# A secured layer that rejected a valid token: the Referer header

*Worked on: November 2026*

My morning monitoring Lambda signs in to each client's ArcGIS organization and runs read-only checks. For one client, the sign-in worked fine, but every check against their secured donor layer was rejected. The token was valid. The layer still said no.

## What went wrong

ArcGIS can tie a token to the referer it was generated for. When the token is requested with a referer, the server expects later requests using that token to come with a matching Referer header. A browser sends one automatically. My Python code didn't.

The monitor uses plain `urllib` requests to keep the Lambda package small. The token request included a referer, but the follow-up queries to the layer didn't send a Referer header at all, so the server rejected them even though the token itself was fine.

## The fix

Send the same constant Referer on every request: the token request and every query that uses the token.

```python
import json, urllib.parse, urllib.request

REFERER = "https://monitor.example.com"   # any constant value, used everywhere

def post(url, params):
    data = urllib.parse.urlencode({**params, "f": "json"}).encode()
    req = urllib.request.Request(url, data=data, headers={"Referer": REFERER})
    with urllib.request.urlopen(req, timeout=30) as resp:
        return json.load(resp)

token = post(TOKEN_URL, {
    "username": user, "password": pw,
    "client": "referer", "referer": REFERER, "expiration": 60,
})["token"]

result = post(f"{LAYER_URL}/query", {
    "where": "1=1", "returnCountOnly": "true", "token": token,
})
```

Once every request carried the matching header, the checks went through.

## Making the next one easier

The other thing I changed was what a failed check records. Before, a failure just showed up as "failed." I couldn't tell from the briefing whether it was a network timeout, an expired login or a permissions problem. Now each failed check records the actual error message from the response.

```python
if "error" in result:
    return {"status": "failed", "detail": result["error"].get("message")}
```

ArcGIS often returns errors inside a normal HTTP 200 response, as an `error` object in the JSON, so checking the status code alone misses them.

## Takeaway

- If a token works for sign-in but a secured layer rejects it, check whether the token is tied to a referer.
- Browsers send Referer for you. Scripts using plain HTTP libraries don't, so set it explicitly on every request.
- Use one constant referer value for both generating the token and using it.
- Record the actual error message on failed checks, so the next problem can be diagnosed from the report itself.
