# 💡 Use Cases

## 🗓️ Daily Prayer Awareness
Ask your AI assistant which prayer is currently active, which is coming next, and how many minutes remain — without opening any app.

> *"Am I still in time for Zohor?"*
> *"How long until Maghrib?"*
> *"What time is Subuh tomorrow in Putrajaya?"*

**Tools used:** `get_current_time` → `get_monthly_prayer_times`

---

## 📅 Meeting & Calendar Scheduling
Avoid scheduling meetings that clash with prayer times. Your assistant can automatically suggest time slots between prayers.

> *"Schedule a 1-hour meeting this afternoon that doesn't clash with Asr or Maghrib."*
> *"What's the best window for a call between 2pm and 6pm today?"*

**Tools used:** `get_monthly_prayer_times` + calendar integration

---

## 🏠 Home Assistant Automation
Pipe prayer times into Home Assistant to trigger smart home scenes — dim lights, silence notifications, turn off the TV — at each waktu solat.

**Tools used:** `get_monthly_prayer_times` → HA automation trigger

---

## 🧭 Mosque Finder While Travelling
When in an unfamiliar area, ask for the nearest surau or masjid and get a direct Waze link to navigate there immediately.

> *"I'm at Mid Valley, find me the nearest surau."*
> *"Which mosque is closest to KLIA right now?"*

**Tools used:** `find_nearest_mosques`

---

## 🌙 Ramadan Planning
Find out when Ramadan begins, plan Sahur and Iftar times for any location, and prepare a full month's schedule in advance.

> *"When does Ramadan start this year?"*
> *"What's the Imsak time for the first day of Ramadan in Kota Bharu?"*

**Tools used:** `get_yearly_islamic_events` → `get_monthly_prayer_times`

---

## 🎉 Islamic Event Reminders & Leave Planning
Get all Malaysian Islamic public holidays for the year in one call — useful for annual leave planning or adding events to your calendar.

> *"What Islamic public holidays are left this year?"*
> *"When is Hari Raya Aidiladha? I need to plan my travel."*

**Tools used:** `get_yearly_islamic_events`

---

## 🤖 n8n / Webhook Automation
Combine with automation platforms like n8n to send prayer time reminders via WhatsApp, Telegram, or email — triggered by a scheduled workflow that reads from this MCP server.

**Tools used:** `get_monthly_prayer_times` → n8n webhook → messaging API

---

## 📊 Grafana / Dashboard Display
Embed live prayer times into a home lab dashboard (e.g. Grafana, Home Assistant dashboard) by polling this server periodically.

**Tools used:** `get_monthly_prayer_times`

---

## 🌐 Notes

- All timestamps are returned in **UTC (ISO 8601)**. Add `+08:00` for Malaysia Standard Time (MYT).
- Location can be specified as a **plain string** (`"Kuala Lumpur"`) or as **GPS coordinates** — whichever is more convenient for your use case.
- Prayer times are location-specific. Even within the same state, coordinates can yield slightly different times.
- Islamic event dates follow **JAKIM's official Malaysia calendar** and are subject to moonsighting confirmation.