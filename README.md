# Hi, I'm Sergey

I build Python tools for chat integrations and automation. I like async APIs that make it clear when a network request happens and what comes back.

## [MatterAio](https://github.com/Sergeydmitr/MatterAio)

![MatterAio — Async Python client for Mattermost](https://raw.githubusercontent.com/Sergeydmitr/MatterAio/main/.github/assets/banner.png)

I created MatterAio to work with Mattermost REST endpoints and WebSocket events in the same Python application. You can send a build notification, follow a thread or write a bot that replies to commands.

[Quickstart](https://sergeydmitr.github.io/MatterAio/quickstart/) · [Build a bot](https://sergeydmitr.github.io/MatterAio/bot/) · [11 runnable examples](https://github.com/Sergeydmitr/MatterAio/tree/main/examples) · [PyPI](https://pypi.org/project/matteraio/)

### Send a build notification

With an open `MattermostClient` and a channel ID, one call creates a post and returns a typed response.

```python
from matteraio import MattermostClient


async def notify_build(client: MattermostClient, channel_id: str) -> str:
    post = await client.posts.create(channel_id=channel_id, message="Build passed!")
    return post.id
```

If you're building a Mattermost integration, [open an issue](https://github.com/Sergeydmitr/MatterAio/issues) to share a use case or request an API endpoint.
