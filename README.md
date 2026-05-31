# React Debugging Checkpoint

This project is a sample React bug shop used to practice debugging component state, props, rendering behavior, and hook side effects.

## Setup

1. Installed dependencies with:

   ```bash
   npm install
   ```

2. Started verification through the project scripts:

   ```bash
   npm test -- --watchAll=false
   npm run build
   ```

The Jest command reports that no test files exist in this sample app. The challenge checks are embedded in the React components through the helpers in `src/bugs/tests.js`.

## React DevTools Debugging Process

1. Open the app with `npm start`.
2. Open the browser React Developer Tools.
3. Inspect the component tree from `App` to each bug page component.
4. Check component props and state values while interacting with controls such as level buttons, like/dislike controls, inventory display, sale timer, and quantity picker.
5. Compare rendered output with the embedded checks shown by each bug page.
6. Fix incorrect state, missing props, stale props, unsafe mutations, and hook dependency issues.
7. Rebuild the app to confirm the code compiles without warnings.

## Issues Found And Fixed

### Unexpected State Changes

- `ShySpider` received no initial `level` prop, so the level display started from an invalid state.
- `BugAttributes` stored the full `useState` return value in one variable and then tried to mutate it like a number.
- Fixed by passing `level={1}` and using `[currentLevel, setCurrentLevel]` correctly.

### Passing Props

- `PilferingPillbug` started with `level: null`, which prevented a valid purchase summary.
- `PurchaseSummary` was called with prop names that did not match its component API.
- The like/dislike handler toggled the current user based on old state instead of the requested like value.
- Removed an unused `useEffect` import.

### Changing Props

- `LikeButton` used a local variable for UI state, so React did not re-render when the value changed.
- `BugAttributes` mutated the incoming `attributes` prop directly, causing stats to compound incorrectly.
- Fixed by using local state for the like value and deriving leveled attributes immutably.

### Unexpected Prop Types

- Popularity was passed as a string while the component expected the numeric enum value.
- Rating was passed as `0`, so the rating section did not render.
- `null` inventory was treated as a low stock number.
- Fixed by passing valid values, rendering rating for valid numeric values, and treating missing inventory as in stock for this sample.

### Hook Side Effects

- `useCallback` was missing its dependency array.
- The analytics batch was mutated directly with `eventBatch.length = 0`.
- The sale timer started an interval without cleanup, which can double-run under React Strict Mode.
- The quantity picker was hidden while refetching, causing it to unmount during fetches.
- Analytics tracking was split across two separate hook instances, so sent event counts were not reflected in the picker.
- Fixed by memoizing `track` with `[]`, clearing the batch through state, cleaning up the timer interval, keeping the picker mounted, and sharing one analytics hook instance.

### Strict Mode

- The strict-mode demo kept an unused local state setter only to force a render-mode switch.
- The mount counter also logged directly to the console from an effect.
- Fixed by removing the unused state setter and the effect log while keeping the explicit strict-mode toggle and mount-count display.

### Delayed Render

- `parseCurrencyAsAmount` included an artificial CPU-heavy loop during every quantity update.
- `QuantityPicker` accepted a `price` prop it never used.
- Fixed by removing the blocking loop and the unused prop.

### Conditional Render

- `isVolumeDiscount` called several checksum helpers that allocated huge arrays before deciding whether a discount applied.
- Fixed by replacing the checksum path with the real condition: a volume discount applies when `quantity > 10`.
- Removed the now-dead helper functions from `src/product-service/index.js`.

### Cascading Render

- `AffectionateBadge` generated random hearts on every parent render, so level changes caused the affection UI to update again.
- Fixed by memoizing the badge and moving static heart classes outside the render path.

### Excessive Render

- The quantity picker was hidden while a promotion query was fetching, which made it disappear during refetches.
- The quantity-change callback was recreated on every parent render.
- Fixed by keeping the picker mounted and memoizing the refetch callback with `useCallback`.

### Context Render

- Every store card received the whole `homeStore` value, so setting one home store caused all list items to re-render.
- The provider also created a fresh context object on every render.
- Fixed by memoizing the store list item, passing a narrow `isHomeStore` boolean, and memoizing the context value.

### Long-Running Render

- Opening the reviews tab immediately rendered hundreds of slow review components and then cleared the catch-ready state.
- Fixed by keeping the reviews view out of the DOM while the bug is catchable, so the urgent state update is visible without waiting on the slow list.

### Deferred Render

- Each address suggestion label blocked rendering with an artificial 50 ms loop.
- Fixed by removing the blocking work and memoizing the address label component.

### Dead Code / Cleanup

- Removed the duplicated `pageHeader-bees` class name in `Home.js`.
- Removed the unused `useEffect` import from `PassingProps.js`.
- Removed the unused `price` prop from `DelayedRender.js`.
- Removed intentionally expensive checksum helpers from `src/product-service/index.js`.
- Replaced the generic Create React App README sections with this checkpoint-specific debugging record.

## Verification

The final production build completed successfully:

```bash
npm run build
```

Result: compiled successfully with no ESLint warnings from the edited code.

Note: `npm test -- --watchAll=false` exits because this sample has no Jest test files. The app uses embedded browser checks instead.
