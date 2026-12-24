# Hi, I'm Geoffrey 👋

**Making frontend development a little less painful since 2011.**

Frontend architecture, developer experience and engineering leadership. Based in Toronto 🇨🇦, with 15 years of building and modernizing web platforms.

I like making complicated things simple, especially for the people who have to maintain them.

## Currently building

### [RSFC · React Single File Components](https://github.com/GeoffreyCasaubon/react-sfc)

I missed Vue-style single-file components in React. So naturally, I built a compiler instead of starting another framework debate.

Meet `Counter.rsfc`:

```html
<script setup lang="ts">
import { useState } from 'react'

const [count, setCount] = useState(0)
</script>

<template>
  <button className={styles.button} onClick={() => setCount(count + 1)}>
    Count: {count}
  </button>
</template>

<style module>
.button { padding: 1rem; border-radius: 8px; }
</style>
```

React hooks, JSX, TypeScript and CSS in one file. Works with Vite and Next.js.

[Read the docs](https://geoffreycasaubon.github.io/react-sfc/) · [Latest release](https://github.com/GeoffreyCasaubon/react-sfc/releases/latest) · [Star it, break it, report it](https://github.com/GeoffreyCasaubon/react-sfc/issues)

---

[Website](https://gcasau.dev/) · [LinkedIn](https://www.linkedin.com/in/geoffrey-casaubon/)
