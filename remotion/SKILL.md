Remotion is a framework for creating videos programmatically with React.

Core ideas:
- A video is rendered from React components over time.
- A video has 4 properties: width, height, durationInFrames, fps.
- Use useCurrentFrame() to get the current frame.
- Use useVideoConfig() to get width, height, fps, and durationInFrames.
- Use AbsoluteFill for full-screen layouts.

Compositions:
- A composition is the combination of a React component and video metadata.
- Register compositions in src/Root.tsx using <Composition>.
- Each Composition should include:
  - id
  - component
  - durationInFrames
  - fps
  - width
  - height
- You can register multiple compositions by wrapping them in a React Fragment.

Example:

import {Composition} from 'remotion';
import {MyComposition} from './MyComposition';

export const RemotionRoot: React.FC = () => (
  <Composition
    id="MyComposition"
    component={MyComposition}
    durationInFrames={150}
    fps={30}
    width={1920}
    height={1080}
  />
);

Rendering:
- Render in Studio with the Render button.
- CLI:
  npx remotion render HelloWorld
  npx remotion render
- Full CLI form:
  npx remotion render <entry-point|serve-url>? <composition-id> <output-location>
- If output-location is omitted, output goes to out.
- Useful flags: --props, --width, --height, --fps, --duration, --sequence, --codec, --crf, --video-bitrate.

Main packages:
- @remotion/renderer: getCompositions(), selectComposition(), renderMedia(), renderStill().
- @remotion/bundler: bundle().
- @remotion/player: <Player>.
- @remotion/media-utils: getVideoMetadata(), getAudioData().
- @remotion/transitions: fade(), slide(), wipe().
