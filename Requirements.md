# Functional (Use Cases)

[Edit on Draw.io](https://www.draw.io/?title=UseCasesDWMS.xml#R3VjBjtowEP0a7jghhD0Cu90eqFopWvVsktnErZOJzECgX1%2BbOCTBrLRqWUKLhLDfzNiZ58mzzchf5vtnxcvsCyYgR9442Y%2F8x5HnMfYw1j8GOdRIGLIaSJVIrFMLROIXWNDGpVuRwKbnSIiSRNkHYywKiKmHcaWw6ru9ouzPWvIUHCCKuXTR7yKhrEZnXtjin0GkmZ05mPm1Yc3jn6nCbWGnG3n%2B6%2FFTm3PeDGXz3GQ8waoD%2BU8jf6kQqW7l%2ByVIQ23DWh336Q3r6bEVFPSeAK8O2HG5heaJp1KHLhKx083UNCPiigyx%2BltAZWjnZpTaca0avwbR03WibaJ0aLjVT6CXUXcWVSYIopLHxlLpStJYRrnUPXaK7CZj89uBIth3IJvcM2AOpA7apbGGlmhbh4HtVu2isonFss6CNmHc1lF6GrklUzcsn5e5DRxu58WmAmWZrDm8I27YNLgdOVOHnBXwHdwrN6ecb8FNI4Kd3I%2BSAsY%2B7uf6A4gOVj%2F5llBDqCjDFAsuV4il9YsxF7ENf5OfDW5VbGe0Sqdf%2FRSoJxaQ9LTT5VCB5CR2fSn9K0LY9Qn5UxKCwUjw7oeE6VAkhI5svGyMop4Ro7fV0jS3uZzHhEqnat59oXVlxdcgv%2BFGkMBCu6yRCHPtII1hcdq%2FlyhN3GO7g7djzKVITSzh9ZUnOBPl0HOEx7%2BgO9Nr6M7M1Vy9wpHtFlgY8e0XXVdXPqoAme9WIJsM9h4%2B%2FEMsDaZWnruH3S9L4WC15Dt6FoHaHc%2BIX0tQ3GjXfyRufnPEbNQtYLdTt4nLtb3YNJwPeOCczIa7qDD3phKZ1b9LYtjkhrcU5p43LtyPX8qEE3Tourtr8DmJH1leutv%2Bf3G0df4j8p9%2BAw%3D%3D)

# Non-functional

Based on SE1 lecture "NF-SRS" by Farhad Mehta. In turn based on ISO 9126.

Partly based on http://www.sqa.net/iso9126.html und EngProj.

## Functionality

### Accuracy

The system should not forward calls to the wrong party.

### Interopability

The system works with web browsers that support Websocket. On the DHT side, it can only communicate with other servers running our product.

### Security

This is a research project which is not focused on security, which would add another layer of complexity.

## Reliability

### Maturity

This is a research project that has no hard requirements on stability. However, we'll still use static code analysis and testing approaches.

## Fault Tolerance

The DHT is quite robust. Our product using this DHT should not crash under normal circumstances, but if it does, it should recover automatically.

This would mean that a connected peer would have to reconnect to still be part of the network. However, connected calls will still work (unless new ICE candidates are needed).

We will trust the client's input to quite some extent, as we're only a messaging service (in essence).

## Recoverability

The information in the DHT still remains if one server should crash. However, it is very likely outdated.

## Usability

### Understandability

The UI should be understandable without any expertise. Any user who once made a video call from his computer should understand the process (think Skype).

### Learnability

The UI should be understandable in an intuitive way. A user who has already set up audio/video properly and knows his way around a computer/smartphone should be able to use the product after 5 minutes without further instructions.

### Operability

The software tells information about its state (e.g. calling, receiving a call, exchanging status info, ...) in an understandable way. The user should always be able to tell what is currently going on and what options he has.

## Efficiency

### Time behavior

Once a call is started, it should be answerable (WebRTC starts connecting directly) within 30 seconds.

## Maintainability

### Analysability

The software should keep a log file on each server on what it's currently doing.

### Changeability

The software should be written in a way, where expected changes can be easily made. E.g., if you know there are gonna be multiple concrete implementations, use an interface. However, it should not foresee probable changes where they're not reasonably expected.

### Stability

The software should employ unit tests and other kinds of automated testing. This ensures that unintended changes should surface quite quickly.

### Testability

The software uses automatic testing wherever possible. A CI system ensures that all tests run and new code is covered by it. 

## Portability

### Adaptability

The software should use a runtime environment that abstracts away as many things as possible. This way, it should be able to run almost anywhere that runtime environment is supported.

### Installability

The software should be installable by a reasonably skilled operator in 30 minutes.

### Replaceability

The software does not need to be easily replacable.