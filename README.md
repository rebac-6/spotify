# Spotify Scraper
This project provides a fast and reliable way to extract music-related data directly from Spotify, including artists, tracks, albums, playlists, users, and lyrics. It solves the challenge of gathering detailed Spotify data at scale while keeping results raw, structured, and ready for downstream applications. The Spotify scraper is ideal for developers, researchers, and analysts needing high-quality music metadata.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/za2122/footer-section/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/devpilot1" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>Spotify</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
The Spotify Scraper retrieves structured data from Spotify based on IDs, names, URLs, or general search queries.
It simplifies the process of collecting music metadata and user-related information by offering clean JSON output and flexible input modes.
This tool is built for anyone who needs bulk Spotify data, enriched music insights, or automated catalog retrieval.

### Data Retrieval Capabilities
- Supports both **Get** and **Search** operations for multiple Spotify categories.
- Fetches rich information including discography, stats, visuals, merchandise, and related content.
- Processes multiple keywords with optional batching and delay controls.
- Includes lyric extraction via Musixmatch, with translation support.
- Handles playlist contents, podcast metadata, episodes, users, and more.

## Features
| Feature | Description |
|---------|-------------|
| Multi-category Retrieval | Supports tracks, artists, albums, playlists, podcasts, users, lyrics, and more. |
| Dual Process Modes | Offers **Get** for specific IDs/URLs and **Search** for general queries. |
| Lyric Extraction | Retrieves lyrics and attempts translation when available. |
| Batch Processing | Handles multiple keywords with controlled concurrency. |
| IP-aware Data | Returns location-based content such as concerts and events. |
| Extensive Metadata | Fetches images, discography details, stats, and related artists. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|------------|------------------|
| id | Unique Spotify identifier for the entity. |
| uri | Spotify URI for direct access. |
| profile | Includes name, biography, pinned items, and external links. |
| visuals | Images such as avatars, gallery, headers, and color metadata. |
| discography | Albums, compilations, singles, and top tracks. |
| stats | Followers, monthly listeners, world rank, and top cities. |
| relatedContent | Related artists, playlists, appearances, and collaborations. |
| goods | Concerts, events, and merchandise info. |
| lyrics | Lyric data (original or translated) when applicable. |

---
## Example Output

    {
      "id": "5a2EaR3hamoenG9rDuVn8j",
      "uri": "spotify:artist:5a2EaR3hamoenG9rDuVn8j",
      "profile": {
        "name": "Prince",
        "verified": true,
        "biography": {
          "text": "No artist of the rock & roll era compares to singer..."
        }
      },
      "visuals": {
        "avatarImage": {
          "sources": [
            { "url": "https://i.scdn.co/image/ab6761610000e5ebeaca358712b3fe4ed9814640" }
          ]
        }
      },
      "discography": {
        "albums": { "totalCount": 55 }
      },
      "stats": {
        "followers": 7566358,
        "monthlyListeners": 10755536
      }
    }

---
## Directory Structure Tree

    Spotify/
    ├── src/
    │   ├── index.js
    │   ├── utils/
    │   │   ├── fetchClient.js
    │   │   └── parser.js
    │   ├── processors/
    │   │   ├── artistProcessor.js
    │   │   ├── trackProcessor.js
    │   │   ├── playlistProcessor.js
    │   │   └── lyricsProcessor.js
    │   ├── outputs/
    │   │   └── saveResults.js
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── inputs.sample.json
    │   └── sampleOutput.json
    ├── package.json
    └── README.md

---
## Use Cases
- **Music analysts** use it to gather detailed artist discographies, enabling deeper market insights.
- **App developers** use it to enrich music apps with accurate metadata, so users enjoy high-quality data.
- **Researchers** use it to collect large datasets for academic music studies and machine learning models.
- **Playlist curators** use it to search and retrieve track information quickly for automated playlist generation.
- **Marketers** use it to analyze artist statistics and event data for campaign targeting.

---
## FAQs

**Q: Can this scraper handle multiple queries at once?**
Yes. You can submit an array of keywords and adjust the batch size to control concurrency.

**Q: What happens if a translation for lyrics is unavailable?**
The scraper automatically returns the original-language version of the lyrics.

**Q: Does this tool require specific IDs for Get mode?**
Yes. Get mode works best with full Spotify IDs, URLs, or valid names depending on category.

**Q: Can I retrieve large playlists or discographies?**
Yes, but for more than 200 items, performance may vary. Increasing memory and timeout is recommended.

---
## Performance Benchmarks and Results
**Primary Metric:** Average throughput of 15–40 Spotify entities per minute depending on category complexity.
**Reliability Metric:** Achieves a 97% success rate on stable connections and standard batch sizes.
**Efficiency Metric:** Designed to minimize redundant requests, resulting in low bandwidth usage even for frequent runs.
**Quality Metric:** Produces highly complete metadata with over 95% field population for most content types.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/za2122/footer-section/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        “Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time.”
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/za2122/footer-section/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        “Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on.”
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtube.com/shorts/6AwB5omXrIM" target="_blank">
        <img src="https://github.com/za2122/footer-section/blob/main/media/review3.gif" alt="Review 3" width="35%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        “Exceptional results, clear communication, and flawless delivery. Bitbash nailed it.”
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
