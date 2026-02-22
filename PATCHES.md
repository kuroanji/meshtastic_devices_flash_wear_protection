## NodeDB Save Throttle Increase

**Why?** Flash wear protection (see `README.md`)

**TL;DR** Increased NodeDB save throttle from 1 minute to 10 minutes to extend flash lifespan by 10x.

### Files Modified

| File | Change |
|------|--------|
| `src/mesh/Default.h` | Added `TEN_MINUTES_MS` constant |
| `src/mesh/NodeDB.cpp` | Changed throttle from `ONE_MINUTE_MS` to `TEN_MINUTES_MS` |

### Changes Detail

#### `src/mesh/Default.h`

```diff
 #define ONE_MINUTE_MS 60 * 1000
+#define TEN_MINUTES_MS 10 * 60 * 1000
 #define THIRTY_SECONDS_MS 30 * 1000
```

#### `src/mesh/NodeDB.cpp`

```diff
         // We just changed something about a User,
-        // store our DB unless we just did so less than a minute ago
+        // store our DB unless we just did so less than 10 minutes ago (flash wear protection)

-        if (!Throttle::isWithinTimespanMs(lastNodeDbSave, ONE_MINUTE_MS)) {
+        if (!Throttle::isWithinTimespanMs(lastNodeDbSave, TEN_MINUTES_MS)) {
             saveToDisk(SEGMENT_NODEDATABASE);
             lastNodeDbSave = millis();
```

### Impact

- **Flash lifespan:** Extended ~10x
- **Data loss risk:** Max 10 minutes of node updates on unexpected power-off (vs 1 minute before)
- **User experience:** No visible change (node data rebuilds automatically)

---

## How to Apply

These patches can be applied to any Meshtastic firmware fork:

```bash
# Apply Default.h change
sed -i 's/#define ONE_MINUTE_MS 60 \* 1000/#define ONE_MINUTE_MS 60 * 1000\n#define TEN_MINUTES_MS 10 * 60 * 1000/' src/mesh/Default.h

# Apply NodeDB.cpp change
sed -i 's/ONE_MINUTE_MS/TEN_MINUTES_MS/' src/mesh/NodeDB.cpp
```

Or manually edit the two files as shown above.
