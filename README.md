# Auto Admin — Gemini + n8n local test

This local prototype tests a fictional Thai property-sales admin powered by the Gemini API.

## Start n8n

From PowerShell in this directory:

```powershell
docker compose up -d
```

Open <http://localhost:5678> and create the local n8n owner account when prompted.

## Import the test workflow

In n8n, choose **Import from File** and select:

```text
workflows/gemini-sales-admin-test.json
```

Open **Gemini Sales Admin - Local Test**, select **Test Customer Message** to edit the fictional customer message, then select **Test workflow**.

The last node returns structured JSON containing the reply, intent, lead temperature, handoff status, and collected lead fields.

## Stop n8n

```powershell
docker compose stop
```

## Important

- The `.env` file contains a secret and is excluded by `.gitignore`.
- Use fictional customer and property data with the Gemini Free Tier.
- This local setup is not yet connected to Facebook and is not suitable for production.

## Facebook Messenger webhook test

The Compose stack also starts a temporary Cloudflare Quick Tunnel. Its public URL changes whenever the tunnel is recreated, so it is only suitable for testing.

Import and activate `workflows/facebook-messenger-webhook-test.json`. In Meta, use:

- Callback URL: `<temporary tunnel URL>/webhook/facebook-messenger`
- Verify token: the value of `FACEBOOK_VERIFY_TOKEN` in `.env`

The test workflow verifies Meta's GET challenge and accepts POST events. It does not send replies until a Page access token and the send-message branch are configured.

The Messenger workflow activates its AI sales-admin mode when a message contains `ติดต่อ` or `สนใจ`. The mode remains active for that sender for 24 hours; messages received before activation are ignored.
