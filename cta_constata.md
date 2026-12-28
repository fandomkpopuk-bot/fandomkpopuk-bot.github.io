# Panduan Redirect `AnnouncementLightbox` (`cta.action` & `page`)

Dokumen ini menjadi acuan format JSON untuk field `announcement.cta` pada payload `API_ENDPOINT_CONTENT` (di-parse oleh `UI/content/announcement.ts` dan dieksekusi di `UI/screens/HomeScreen.tsx`).

---

## 1. Struktur Dasar `announcement.cta`

```json
"announcement": {
  "id": "promo-stories-2026-12",
  "badge": "NEW FEATURE",
  "title": "Idol Stories is Live!",
  "description": "Check out the latest daily stories and react directly in AI Chat.",
  "image": "https://example.com/banner.jpg",
  "rewards": [
    { "icon": "circle-slice-8", "text": "Daily idol photo updates" }
  ],
  "cta": {
    "label": "View Stories",
    "action": "open_page",
    "page": "FakeChat",
    "params": {
      "initialTab": "stories"
    }
  },
  "start_date": "2026-12-01",
  "end_date": "2027-01-31"
}
```

- **`action`**: `"open_page"` (buka layar di dalam aplikasi) atau `"open_url"` (buka link eksternal `cta.url` via browser/store).
- **`page`**: Wajib salah satu nilai yang terdaftar di `AnnouncementPage` (`types/content.ts` & `UI/content/announcement.ts`). Nilai di luar daftar akan diabaikan oleh validator (`page: undefined`).
- **`params`**: Objek opsional `Record<string, string>` yang diteruskan sebagai `route.params` ke layar tujuan.

---

## 2. Daftar Lengkap Target `page` (`open_page`)

### A. Tab Utama (`MainTabs`)

| `page` | Deskripsi | `params` Opsional | Prasyarat Feature Flag |
|---|---|---|---|
| `Home` | Menutup lightbox dan tetap di Home | — | — |
| `Library` | Pindah ke tab **Music / Library** | — | — |
| `Gallery` | Pindah ke tab **Photo / Gallery** | — | `isNewGalleryEnabled: true` |
| `FakeChat` | Pindah ke tab **Fake Chat** | `{ "initialTab": "logs" \| "chat" \| "stories" \| "contacts" }` | `isVideoCallEnabled: true` atau `isChatEnabled: true` |

### B. Stack Screens & Aksi Khusus

| `page` | Deskripsi | `params` | Catatan |
|---|---|---|---|
| `Trivia` | Membuka **Arcade Game** (*Guess The Lyrics*) | — | Lewat `openGame()` (mengikuti kuota run / ad toll); butuh `isMinigameEnabled: true` |
| `Event` | Membuka halaman detail **Event** | `{ "eventId": "<id_event>" }` | `eventId` dari `event_list[].id` |
| `NewsDetail` | Membuka artikel **News** | `{ "articleId": "<id_artikel>" }` | `articleId` dari `news_list[].id` |
| `MemberProfile` | Membuka profil **Member** | `{ "name": "<nama_member>" }` | Cocok case-insensitive ke `band_detail.members` |
| `ChatRoom` | Langsung masuk **AI Chat Room** idol | `{ "memberName": "<idol_name>" }` | Cocok case-insensitive ke `video_call_list` |
| `StoryViewer` | Langsung buka fullscreen **Idol Stories** | `{ "initialIdolName": "<idol_name>" }` | Idol harus punya array `stories` di `video_call_list` |
| `FanPassport` | Membuka **My Fan Passport** | — | Untuk entry point resmi, aktifkan `isTrackingPasportCard: true` |
| `NowPlaying` | Membuka layar **Now Playing** | — | Memutar `activeSong` saat ini |
| `FullLyrics` | Membuka layar **Full Lyrics** | — | Menampilkan lirik `activeSong` (butuh `isLyricsEnabled: true`) |

---

## 3. Contoh JSON Siap Pakai

### Buka Tab `Stories` di `FakeChat`
```json
"cta": {
  "label": "See Idol Stories",
  "action": "open_page",
  "page": "FakeChat",
  "params": {
    "initialTab": "stories"
  }
}
```

### Buka Fullscreen Story Idol Tertentu (`StoryViewer`)
```json
"cta": {
  "label": "Watch Felix's Story",
  "action": "open_page",
  "page": "StoryViewer",
  "params": {
    "initialIdolName": "Felix"
  }
}
```

### Buka AI Chat Langsung dengan Idol (`ChatRoom`)
```json
"cta": {
  "label": "Chat with Felix",
  "action": "open_page",
  "page": "ChatRoom",
  "params": {
    "memberName": "Felix"
  }
}
```

### Buka Event Score-Race (`Event`)
```json
"cta": {
  "label": "Join Giveaway",
  "action": "open_page",
  "page": "Event",
  "params": {
    "eventId": "december-2026"
  }
}
```

### Buka Link Eksternal (`open_url`)
```json
"cta": {
  "label": "Download New App",
  "action": "open_url",
  "url": "https://play.google.com/store/apps/details?id=com.example.app"
}
```
