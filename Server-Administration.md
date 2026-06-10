# Server Administration

Nourished fully supports dedicated NeoForge servers and multiplayer. Both **Nourished** and **MarieLib** must be installed on the server and all connecting clients.

---

## 📦 Installing on a Server

| Component | Server | Clients |
|---|---|---|
| MarieLib 1.0.0+ | ✅ Required | ✅ Required |
| Nourished | ✅ Required | ✅ Required |

Before opening to players, verify matching versions of Minecraft, NeoForge, MarieLib, and Nourished.

---

## 🌐 Multiplayer

Nutrition values are server-authoritative. The server controls nutrient levels, effects, and classifications. Clients receive synchronized data automatically.

If players report mismatched nutrition values:

1. Verify same Nourished and MarieLib versions
2. Run `/nourished reload`
3. Have affected players rejoin

For sync infrastructure details, see [MarieLib Multiplayer & Sync](https://github.com/kgbcupcake/MarieLib/wiki/Multiplayer-and-Sync).

---

## 🔄 Reloading

After datapack changes:

```
/nourished reload
```

If only classifications changed:

```
/nourished invalidatecache
```

---

## 🧰 Useful Commands

| Command | Purpose |
|---|---|
| `/nourished report [player]` | Nutrition report |
| `/nourished value <key> [player]` | Nutrient detail |
| `/nourished reload` | Reload all data |
| `/nourished invalidatecache` | Clear classification cache |

For the full command reference including diagnostics, see the [MarieLib Commands Reference](https://github.com/kgbcupcake/MarieLib/wiki/Commands-Reference).

---

## 🔍 Troubleshooting

**Food shows no nutrients**

Run `/nourished debug held` and review the trace — see [MarieLib Diagnostics](https://github.com/kgbcupcake/MarieLib/wiki/Diagnostics-and-Tracing).

**Datapack changes not appearing**

Run `/nourished reload`, then `/nourished invalidatecache` if needed.

---

## 📚 Related Pages

- [Getting Started](Getting-Started)
- [Configuration](Configuration)
- [Datapack Support](Datapack-Support)
- [MarieLib Server Administration](https://github.com/kgbcupcake/MarieLib/wiki/Server-Administration)
