# Expect-CT middleware

The `Expect-CT` HTTP header tells browsers to expect Certificate Transparency. For more, see [MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Expect-CT).

**This header is obsolete and is no longer supported.** This module is still supported but new new features will be added.

Usage:

```javascript
const expectCt = require("expect-ct");

// Sets Expect-CT: max-age=123
app.use(expectCt({ maxAge: 123 }));

// Sets Expect-CT: enforce, max-age=123
app.use(
  expectCt({
    enforce: true,
    maxAge: 123,
  })
);

// Sets Expect-CT: enforce, max-age=30, report-uri="https://example.com/report"
app.use(
  expectCt({
    enforce: true,
    maxAge: 30,
    reportUri: "https://example.com/report",
  })
);
```
