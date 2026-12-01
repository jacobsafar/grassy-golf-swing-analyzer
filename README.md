# Golf Swing Analyzer by Grassy

AI golf swing analysis for Claude. Upload a swing video and Grassy scores it and measures it with 3D body tracking: a Swing Score out of 100 with a grade and what cost you points, then posture, hip and chest turn, sway and slide, head movement, early extension and more, each judged against a same-view tour range. On down-the-line clips where the ball stays in view, it also traces the ball and estimates the flight (an estimate from video, not a launch monitor). The panel in the chat shows your swing video with lines drawn at each key position. Claude then coaches you from those measurements: one priority tied to your miss, a drill, and a check for your next swing. You can also compare your swing with tour players Grassy has measured, or with another swing you upload, such as your own best one.

## What's included

- **Connector:** Grassy's remote MCP server at `https://mcp.grassy.golf/mcp`, with tools to start an analysis, get results, list your swings and compare swings.
- **Skill:** `golf-swing-coach`, which teaches Claude how to run an analysis, give filming tips and coach from the results without overclaiming.

## Requirements

- A Grassy account. You sign in with your phone number at grassy.golf the first time you connect.
- Swing analysis is part of Grassy plans. An account without a plan gets one free analysis to try it. See https://www.grassy.golf/plans.

## What it sends and stores

- **Your swing video:** uploaded by you in the Grassy panel in the chat (or on a grassy.golf page) straight to Grassy's storage. It is not sent to Claude. Grassy analyzes it to produce the Swing Score, body-movement measurements and, where possible, a ball-flight estimate.
- **Stored under your Grassy account:** the video, the score, the measurements and key frames. You can delete them in Grassy.
- **Shared with Claude:** the analysis results (Swing Score, measurements, ball-flight estimate, coaching reference text and key frames) are returned to Claude in your conversation.
- **Kept by Grassy for the connection:** hashed sign-in tokens and a usage count. No ads, and no data sold.

The plugin itself runs no local code. It only declares the remote connector and the coaching skill.

Privacy: https://www.grassy.golf/privacy · Terms: https://www.grassy.golf/terms · Support: support@grassy.golf

## Example prompts

- "Analyze my golf swing."
- "Why do I keep slicing my driver?"
- "Compare my swing to Jon Rahm's."
- "Give me one drill for my early extension."
