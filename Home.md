![eSolatMCP](https://github.com/user-attachments/assets/0ad3b631-1f0d-4906-9e9e-442a009ff89e)

**eSolat MCP** is a [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) server that brings Malaysian Islamic prayer times, Islamic calendar events, and mosque discovery to any MCP-compatible AI assistant.

Data is sourced from **JAKIM** and **Aladhan** API, ensuring accuracy aligned with Malaysia's official prayer time authority and Aladhan for global prayer time.

---

## 📦 Available Tools

| Tool | Description |
|---|---|
| `get_current_time` [link](GetCurrentTime) | Returns the current UTC server timestamp |
| `get_monthly_prayer_times` [link](GetMonthlyPrayerTimes) | Fetches full monthly prayer schedule for any location |
| `get_yearly_islamic_events` [link](GetYearlyIslamicEvents) | Returns major Islamic calendar events for a given year |
| `find_nearest_mosques` [link](FindNearestMosques) | Finds verified masjid/surau near a location with navigation links |

---

## 💡 Use Cases

See the [Use Cases](UseCases) page for example queries, automation ideas, and integration patterns.

---

## 🌐 General Notes

- All timestamps are returned in **UTC (ISO 8601)**. Add `+08:00` for Malaysia Standard Time (MYT).
- Location can be provided as a **plain string** (e.g. `"Kajang, Selangor"`) or as **GPS coordinates** (`latitude` + `longitude`).
- Prayer times are **location-specific** — even within the same state, coordinates can yield slightly different results.
- Islamic event dates follow **JAKIM's official takwim calendar** for Malaysia.

[![esolat-mcp MCP server – quality and maintenance score on Glama](https://glama.ai/mcp/servers/zubir2k/esolat-mcp/badges/card.svg)](https://glama.ai/mcp/servers/zubir2k/esolat-mcp)

---

## 🔗 Links

- [eSolat MCP on PyPI](https://pypi.org/project/esolat-mcp/)
- [JAKIM e-Solat Portal](https://www.e-solat.gov.my/)
- [Aladhan Prayer Times API](https://aladhan.com/prayer-times-api)
- [Model Context Protocol](https://modelcontextprotocol.io/)
