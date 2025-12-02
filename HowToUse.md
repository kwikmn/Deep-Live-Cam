# How to Use Deep Live Cam

## Live Webcam Mode

To use the application with your webcam for real-time face swapping, follow these steps:

### 1. Select a Face (Top Left Button)
*   **What to upload:** The image of the **character** you want to look like.
*   **Tip:** Use a clear, front-facing photo of that person for the best results.

### 2. Select a Target (Top Right Button)
*   **Action:** **Leave this EMPTY.**
*   **Why:** This button is only used if you want to swap faces on a pre-recorded video file or a static photo. For live webcam usage, the "target" is your live video feed.

### 3. Start Live Mode (Bottom Section)
*   Look at the bottom of the window for the **"Select Camera"** dropdown.
*   Choose your webcam from the list.
*   Click the **"Live"** button next to it.

---

## How to Stream to Discord / Zoom / Teams

Deep Live Cam now has a **built-in virtual webcam feature** that streams directly to apps like Discord, Zoom, and Teams without needing OBS Studio running.

### Prerequisites
*   **OBS Studio must be installed** (you only need it installed for the driver - you don't need to run it)
*   Download from [obsproject.com](https://obsproject.com/) if you don't have it yet

### Step-by-Step Instructions

> [!IMPORTANT]
> **Order matters!** You must start Live mode BEFORE toggling "Stream to Camera"

1.  **Start Deep Live Cam** and select your character face image
2.  **Select your webcam** from the dropdown
3.  **Click "Live"** to start the preview window
4.  **Toggle "Stream to Camera" ON** (located in the left column, above "Mouth Mask")
5.  **Check the terminal** - you should see: `Virtual Camera started: OBS Virtual Camera (WIDTHxHEIGHT)`
6.  **Open Discord/Zoom/Teams** and select **"OBS Virtual Camera"** as your camera

### Troubleshooting
*   If you don't see "OBS Virtual Camera" in Discord:
    *   Make sure OBS Studio is installed (version 26.0 or later)
    *   Restart Discord after toggling "Stream to Camera" ON
    *   Check the terminal window for error messages
*   The toggle only works when Live mode is active - toggling it while idle does nothing

