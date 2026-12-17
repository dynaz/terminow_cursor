# Andaman MCP

Remote HTTPS MCP integration for the ANDAMAN YouTube Publisher (`https://mcp.andamansystem.com/mcp`, streamable HTTP). Sign-in happens through Cloudflare Access OAuth in the browser when Cursor connects; the origin re-verifies the Access JWT (and the e-mail allow-list, if configured) on every request.

Exposed tools include `get_channel`, `validate_media`, `render_still_image_video`, `analyze_loudness`, `mastering_profiles`, `list_artwork`, `import_artwork`, `sync_artwork_github`, `create_upload_draft`, `get_upload_status` and `upload_video_private`. Uploads are private-only, and drafts still require operator approval through the `andaman-yt approve` CLI: no MCP tool can approve, publish or make a video public.

First ask Cursor to call `get_channel` only and confirm the channel identity before rendering or uploading anything. See the [marketplace README](../../README.md) for installation.
