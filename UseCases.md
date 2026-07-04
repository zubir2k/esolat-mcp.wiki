# 💡 Use Cases

Practical examples of how **eSolat MCP** can be used in AI assistant queries, home automation, and developer integrations.

---

## 1. Daily Prayer Awareness

Stay on top of prayer times through natural conversation with your AI assistant — no app needed.

**Example prompts:**
> *"Am I still in time for Zohor?"*
> *"How long until Maghrib?"*
> *"What time is Subuh tomorrow in Putrajaya?"*
> *"Which prayer is coming up next?"*

**Tools used:**
1. [`get_current_time`](GetCurrentTime) — fetch current UTC
2. [`get_monthly_prayer_times`](GetMonthlyPrayerTimes) — fetch today's schedule
3. AI compares both and gives a precise countdown

---

## 2. Meeting & Calendar Scheduling

Avoid scheduling conflicts with prayer times. Your assistant can suggest time slots between prayers automatically.

**Example prompts:**
> *"Schedule a 1-hour meeting this afternoon that doesn't clash with Asr or Maghrib."*
> *"What's a good window for a call between 2pm and 6pm today?"*
> *"Block my calendar around prayer times for the whole week."*

**Tools used:**
1. [`get_monthly_prayer_times`](GetMonthlyPrayerTimes) — fetch the week's schedule
2. Pair with a calendar integration (e.g. Google Calendar MCP) to create blocks automatically

---

## 3. Mosque Finder While Travelling

When in an unfamiliar area, find the nearest surau or masjid and navigate there instantly.

**Example prompts:**
> *"I'm at Mid Valley, find me the nearest surau."*
> *"Which mosque is closest to KLIA right now?"*
> *"Find a masjid within 3km of Bukit Bintang."*

**Tools used:**
1. [`find_nearest_mosques`](FindNearestMosques) — returns sorted list with Waze/Google Maps deep links
2. Tap the Waze link — navigation starts immediately

---

## 4. Ramadan Planning

Plan Sahur and Iftar times, find out when Ramadan begins, and prepare a full month's schedule in advance.

**Example prompts:**
> *"When does Ramadan start this year?"*
> *"What's the Imsak time for the first day of Ramadan in Kota Bharu?"*
> *"Give me the full Ramadan prayer schedule for Shah Alam."*

**Tools used:**
1. [`get_yearly_islamic_events`](GetYearlyIslamicEvents) — identify Ramadan start date
2. [`get_monthly_prayer_times`](GetMonthlyPrayerTimes) — fetch Subuh (Imsak) and Maghrib (Iftar) times for that month

---

## 5. Islamic Event & Holiday Planning

Get all major Islamic milestones for the year in a single call — useful for leave planning, travel bookings, and event reminders.

**Example prompts:**
> *"What Islamic public holidays are left this year?"*
> *"When is Hari Raya Aidiladha? I need to plan my travel."*
> *"How many days until Maulidur Rasul?"*

**Tools used:**
1. [`get_yearly_islamic_events`](GetYearlyIslamicEvents) — full year calendar in one call
2. [`get_current_time`](GetCurrentTime) — calculate days remaining until the event

---

## 6. Home Assistant Automation

Pipe prayer times into Home Assistant to trigger smart home scenes at each waktu solat — dim lights, silence notifications, pause media.

**Example automation flow:**
1. Scheduled HA automation calls eSolat MCP at midnight to fetch the next day's prayer times
2. Dynamic time triggers are set for each waktu
3. At each prayer time: lights dim, TV pauses, phone goes to silent mode

**Tools used:**
- [`get_monthly_prayer_times`](GetMonthlyPrayerTimes)

> 💡 eSolat MCP integrates natively with Home Assistant via the [homeassistant-esolattakwim](https://github.com/zubir2k/homeassistant-esolattakwim) custom component.

---

## 7. n8n / Webhook Automation

Send prayer time reminders via WhatsApp, Telegram, or email — triggered by a scheduled n8n workflow that reads from eSolat MCP.

**Example flow:**
1. n8n cron job runs every morning
2. Calls eSolat MCP → `get_monthly_prayer_times` for today
3. Schedules n8n delay nodes for each prayer time
4. Sends reminder via Evolution API (WhatsApp) or Telegram bot 15 minutes before each waktu

**Tools used:**
- [`get_monthly_prayer_times`](GetMonthlyPrayerTimes)
- [`get_current_time`](GetCurrentTime)

---

## 8. Dashboard Display

Embed live prayer times into a home lab or office dashboard (Grafana, Home Assistant dashboard, custom web UI) by polling eSolat MCP periodically.

**Example:**
- Grafana panel showing today's full prayer schedule with countdown to next waktu
- Home Assistant Lovelace card displaying current and upcoming prayer times

**Tools used:**
- [`get_monthly_prayer_times`](GetMonthlyPrayerTimes)
- [`get_current_time`](GetCurrentTime)

---

## Tool Quick Reference

| Use Case | Primary Tool | Supporting Tool |
|---|---|---|
| Prayer countdown | `get_monthly_prayer_times` | `get_current_time` |
| Meeting scheduling | `get_monthly_prayer_times` | — |
| Mosque navigation | `find_nearest_mosques` | `get_current_time` |
| Ramadan planning | `get_yearly_islamic_events` | `get_monthly_prayer_times` |
| Holiday planning | `get_yearly_islamic_events` | `get_current_time` |
| HA automation | `get_monthly_prayer_times` | — |
| n8n reminders | `get_monthly_prayer_times` | `get_current_time` |
| Dashboard display | `get_monthly_prayer_times` | `get_current_time` |
