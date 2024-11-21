This guide will help you get started with Fiorino.AI to track your LLM costs.

## 1. Start the Docker Container

```bash
docker run --rm -it \
  -p 8000:8000 \
  -e DATABASE_URL="postgresql://user:password@host:5432/db" \
  ghcr.io/fiorino-ai/fiorino-ai:latest
```

The dashboard will be available at [localhost:8000/app](http://localhost:8000/app)

## 2. Create Admin User

```bash
# If using docker run
docker exec -it <container_name> python -m app.scripts.create_user

# If using docker-compose
docker-compose exec api python -m app.scripts.create_user
```

You'll be prompted to:
1. Enter an email address
2. The system will generate a secure password
3. **Important**: Save the generated password securely - it will only be shown once!

## 3. Create a Realm

1. Log in to the dashboard at [localhost:8000/app](http://localhost:8000/app)
2. Create a new realm following the wizard

![Wizard Create Realm](https://github.com/user-attachments/assets/609f2356-43b1-4170-9f63-4d142e06e776)

## 4. Setup LLM Pricing

1. Navigate to "LLM Models" section
2. Click "Add New Model"
3. Fill in the model details:
   - Provider Name (e.g., "openai")
   - Model Name (e.g., "gpt-4")
   - Price per unit
   - Unit type (usually "tokens")
   - Overhead percentage (optional)

Remember the `provider_name` and `llm_model_name` you set - you'll need these for the API calls.

![Cost Management](https://github.com/user-attachments/assets/5617b1bc-ed36-4d9e-92be-f62d08a3eea9)

## 4. Create API Key

1. In the dashboard, go to "API Keys" section
2. Click "Create New API Key"
3. Give your key a name
4. Copy and save the API key securely - it will only be shown once!

![API Integration](https://github.com/user-attachments/assets/2a7456c3-cdd8-4ced-acd8-84d54989f120)

## 5. Track LLM Usage

Use the `/api/v1/usage/track` endpoint to track your LLM usage. You can track usage in two ways:

### Option 1: Using Token Counts

```bash
curl -X POST "http://localhost:8000/api/v1/usage/track" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "provider_name": "openai",
    "llm_model_name": "gpt-4",
    "input_tokens": 100,
    "output_tokens": 50,
    "external_id": "user123"
  }'
```

### Option 2: Using Message Text

```bash
curl -X POST "http://localhost:8000/api/v1/usage/track" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "provider_name": "openai",
    "llm_model_name": "gpt-4",
    "message": "Your message text here",
    "external_id": "user123"
  }'
```

### API Payload Fields

| Field | Description | Required |
|-------|-------------|----------|
| `provider_name` | LLM provider name (must match pricing setup) | Yes |
| `llm_model_name` | Model name (must match pricing setup) | Yes |
| `input_tokens` | Number of input tokens | Only if not using `message` |
| `output_tokens` | Number of output tokens | Only if not using `message` |
| `message` | Text message to auto-calculate tokens | Only if not using token counts |
| `external_id` | Your user/session ID for tracking | Yes |

**Important Notes:**
- Use either `input_tokens`+`output_tokens` OR `message`, not both
- `provider_name` and `llm_model_name` must exactly match what you set in LLM pricing
- `external_id` helps you track usage per user/session in your application
- The API will return cost calculations based on your pricing setup

## 6. View Usage Analytics

1. Go to the dashboard at [localhost:8000/app](http://localhost:8000/app)
2. Navigate to "Usage Analytics"
3. You can:
   - View total costs
   - See usage by model
   - Track costs per user
   - Export usage data

## Next Steps

- Set up usage limits
- Configure billing integration [coming soon]
- Explore custom insights [coming soon]
- Check out [full documentation](https://github.com/fiorino-ai/fiorino-ai/wiki) for advanced features

Need help? Open an issue on our [GitHub repository](https://github.com/fiorino-ai/fiorino-ai)!