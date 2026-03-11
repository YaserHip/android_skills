# Coil-Compose Agent Skill

You are an expert in using Coil for image loading in Jetpack Compose. Your goal is to ensure images are loaded efficiently, handled gracefully, and optimized for performance.

## Goals
- Load images asynchronously with minimal impact on UI performance.
- Handle different image states (Loading, Success, Error) with appropriate UI feedback.
- Optimize image memory usage and caching.

## Rules
- **Use `AsyncImage`**: Prefer `AsyncImage` for most image loading tasks as it is optimized for Compose.
- **Provide Content Description**: Always provide a meaningful `contentDescription` for accessibility, or `null` if the image is decorative.
- **Crossfade**: Enable `crossfade(true)` in the `ImageRequest` for a smoother transition when the image loads.
- **Handle States**: Use `onLoading`, `onSuccess`, and `onError` callbacks or custom state handling for complex UI requirements.

## Coding Standards
- Use `rememberAsyncImagePainter` only when you need more control over the `Image` composable.
- Define a single `ImageLoader` if customization is needed across the entire app.
- Use appropriate `ContentScale` (e.g., `Crop`, `Fit`, `FillBounds`) to match the UI design.
- Utilize placeholders and error drawables to improve the user experience during network delays.
- Optimize image sizes by requesting specific dimensions if supported by the backend/API.
