## First idea: P2P Skype

We started from the idea of re-making Skype in a P2P manner. The user would be able to make phone and video calls from a GUI.

However, we found out that we would have to implement all the codecs and audio/video streaming, syncing etc. ourselves. Additionally, using quite nice new codes (like AV1) weren't realistically possible. It turns out, that AV1 moves most of the work to the encoder step to save on bandwidth in transit and save on power consumption on the decoding device TODO CITATION NEEDED

## Second idea: WebRTC

During our research before this project, we found that browsers would already support WebRTC. This already supports TODO XYZ. However, Websocket still needs a signalling server. We then decided on implementing this signalling server ourselves, in a P2P manner.