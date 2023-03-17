# `Grid`

Mathberet's grid is created with [react-grid-layout](https://github.com/react-grid-layout/react-grid-layout), a drag-n-drop + resize grid component for react. View their [docs](https://github.com/react-grid-layout/react-grid-layout#usage) and [demos](https://github.com/react-grid-layout/react-grid-layout#demos) for reference!

## Blocks

To edit Mathberet pages, we use different types of block components, each suffixed with `Content` and located in [`src\renderer\components\Page\Grid\Blocks`](https://github.com/yonatanmgr/mathberet/blob/master/src/renderer/components/Page/Grid/Blocks):

### [`TextBlockContent`](https://github.com/yonatanmgr/mathberet/blob/master/src/renderer/components/Page/Grid/Blocks/TextBlock.tsx)

- Powered by [slate](https://github.com/ianstormtaylor/slate)
- `TextBlock.tsx`'s code is a modified version of slate's example of a [markdown shortcuts editor](https://www.slatejs.org/examples/markdown-shortcuts) ([source code](https://github.com/ianstormtaylor/slate/blob/main/site/examples/markdown-shortcuts.tsx)). Shortcuts are defined in the `SHORTCUTS` const, and are switched in the `Element` function to return their respective slate element.

### [`MathBlockContent`](https://github.com/yonatanmgr/mathberet/blob/master/src/renderer/components/Page/Grid/Blocks/MathBlock.tsx)

- Powered by [MathLive](https://github.com/arnog/mathlive)
- 🚧

### [`GraphBlockContent`](https://github.com/yonatanmgr/mathberet/blob/master/src/renderer/components/Page/Grid/Blocks/GraphBlock.tsx)

- Powered by [Mafs](https://github.com/stevenpetryk/mafs)
- 🚧

### [`DrawBlockContent`](https://github.com/yonatanmgr/mathberet/blob/master/src/renderer/components/Page/Grid/Blocks/DrawBlock.tsx)

- Powered by [tldraw](https://github.com/tldraw/tldraw)
- 🚧

# `ToolsPanel`

🚧
