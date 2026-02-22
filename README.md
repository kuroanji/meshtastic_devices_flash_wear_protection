# Meshtastic devices Flash Wear Protection

## TL;DR

Increased NodeDB save throttle from 1 minute to 10 minutes.

## Why?

nRF52840 (and similar MCUs) internal flash has limited write endurance:
- **Guaranteed:** 10,000 erase/write cycles per page
- **Typical:** ~100,000 cycles (but not guaranteed)

NodeDB is saved to flash with a `throttle mechanism`. The original 1-minute throttle could cause premature flash wear in active mesh networks with frequent node updates.

## What Gets Written

Only `SEGMENT_NODEDATABASE` is written automatically and frequently. Other segments are user-triggered:

| Segment | Trigger | Frequency |
|---------|---------|-----------|
| **NODEDATABASE** | Node updates | Auto, throttled |
| CONFIG | Menu/settings | User action (rare) |
| MODULECONFIG | Module settings | User action (rare) |
| DEVICESTATE | Boot recovery | Once at boot |
| CHANNELS | Channel changes | User action (rare) |

## Changes

**Before (1 min):** Max data loss on unexpected power-off = 1 minute of node updates

**After (10 min):** Max data loss on unexpected power-off = 10 minutes of node updates


This is acceptable because:

1. Node data is automatically rebuilt when nodes transmit again
2. Important data (config, channels, owner) is saved immediately on change
3. Clean shutdown (`nodeDB->saveToDisk()`) saves everything
4. Lost node data = minor inconvenience, worn flash = device failure

## Result

10x increase in flash lifespan with minimal impact on data integrity. For devices in active mesh networks, this change extends expected flash life from ~1-5 years to ~12-50+ years.

## HowTo

Read `PATCHES.md`
