# Storyboarder

A local web app for visualizing and organizing video production storyboards.

## Features

- **Sheet-like interface** - Grid view showing all shots and scenes in order
- **Scene/Shot organization** - Hierarchical structure with progress tracking
- **Per-shot details:**
  - Shot number, duration, type, camera movement
  - Visual description
  - Text overlay preview
  - AI generation prompts (for tools like Midjourney, DALL-E, etc.)
  - Asset upload field (drag & drop or click to upload)
  - Personal notes
- **Multiple views:** Storyboard, Timeline, Assets
- **Progress tracking** - See completion percentage per scene and overall
- **Data persistence** - Saves to browser localStorage
- **Export/Import** - Save and restore your progress

## Usage

1. Open `storyboarder.html` in your browser (just double-click)
2. Drop your production spec JSON file onto the page
3. Browse scenes and shots
4. For shots with AI prompts, copy the prompt, generate your asset
5. Upload/drag assets onto each shot card
6. Track progress and export when done

## JSON Format

The app expects a production spec JSON with this structure:

```json
{
  "metadata": {
    "title": "Your Project Title",
    "duration_estimate": 120,
    "fps": 24,
    "aspect_ratio": "16:9"
  },
  "scenes": [
    {
      "scene_id": "scene_1",
      "title": "Scene Title",
      "duration": 30,
      "shots": [
        {
          "shot_id": "shot_1",
          "duration": 10,
          "visual_description": "Description of what should be shown",
          "shot_type": "wide",
          "camera_movement": "static",
          "text_overlay": {
            "content": "Text to show",
            "style": "Bold",
            "position": "center"
          },
          "asset_references": ["footage_1", "image_1"]
        }
      ]
    }
  ],
  "assets": {
    "footage": [...],
    "images": [...],
    "motion_graphics": [...],
    "3d": [...]
  }
}
```

## License

MIT
