# ai-image-api — Python SDK

> Simple Python wrapper for [api.pau1.cloud](https://api.pau1.cloud) — the cheapest pay-as-you-go AI image generation API.

## Installation

```bash
pip install requests  # No special SDK needed — pure REST
```

## Quick Start

```python
import requests

class AIImageAPI:
    def __init__(self, api_key: str):
        self.api_key = api_key
        self.base_url = "https://api.pau1.cloud"
    
    def generate(self, prompt: str, **kwargs) -> dict:
        """Generate an AI image from a text prompt."""
        response = requests.post(
            f"{self.base_url}/generate-image",
            headers={
                "x-api-key": self.api_key,
                "Content-Type": "application/json"
            },
            json={
                "prompt": prompt,
                "style": kwargs.get("style", "photorealistic"),
                "aspect_ratio": kwargs.get("aspect_ratio", "1:1"),
                "output_format": kwargs.get("output_format", "jpg")
            }
        )
        return response.json()
    
    def credits(self) -> int:
        """Check remaining credits."""
        response = requests.get(
            f"{self.base_url}/account",
            headers={"x-api-key": self.api_key}
        )
        return response.json().get("credits", 0)

# Usage
client = AIImageAPI("your-api-key")
result = client.generate(
    "a photorealistic portrait of a friendly robot",
    style="photorealistic",
    aspect_ratio="16:9"
)
print(result["image_url"])
```

## Pricing

Get API keys at **[api.pau1.cloud](https://api.pau1.cloud)**:

| Pack | Price | Per Image |
|------|-------|-----------|
| Starter (10) | $4.99 | $0.50 |
| Pro (50) | $14.99 | $0.30 |
| Studio (200) | $39.99 | $0.20 |

No subscription. Credits never expire. First image free (no signup).

## Parameters

| Parameter | Type | Options |
|-----------|------|---------|
| `prompt` | string | Your image description |
| `style` | string | `photorealistic`, `digital-art`, `illustration`, `anime` |
| `aspect_ratio` | string | `1:1`, `16:9`, `9:16`, `4:3`, `3:4` |
| `output_format` | string | `jpg`, `png` |

## Use Cases

```python
# E-commerce product images
result = client.generate("white sneakers on clean white background", style="photorealistic")

# Social media content
result = client.generate("motivational quote background, gradient colors", aspect_ratio="9:16")

# Blog thumbnails
result = client.generate("team collaboration concept, modern office", aspect_ratio="16:9")

# App icons
result = client.generate("minimal flat icon, blue color, technology theme", aspect_ratio="1:1")
```

## Try Free

```python
# No API key needed for 1 free demo per day
response = requests.post(
    "https://api.pau1.cloud/demo",
    json={"prompt": "a beautiful mountain landscape at sunrise"}
)
print(response.json())  # Returns image URL
```

---

**[Get your API key →](https://api.pau1.cloud)**
