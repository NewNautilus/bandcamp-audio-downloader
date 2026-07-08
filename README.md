[Bandcamp Audio Downloader](https://apify.com/easyapi/bandcamp-audio-downloader?fpr=data)

Extract and download audio tracks from Bandcamp with ease! This actor helps you retrieve direct download links, metadata, and audio information from any Bandcamp track or album page.

## Features ✨

- 🎯 Extract direct MP3 download links
- 📝 Retrieve comprehensive track metadata
- 🖼️ Get high-quality artwork thumbnails
- ⏱️ Track duration information
- 🎨 Support for various audio qualities
- 🚀 Fast and efficient processing

## Use Cases 🎯

- Music archiving and collection
- Audio content analysis
- Music library management
- Research and data collection
- Content aggregation

Simply provide an array of Bandcamp track or album URLs, and the actor will process each link.

## Output 📊

For each processed URL, you'll receive detailed information including:

- Direct download URL
- Track title
- Audio duration
- Thumbnail URL
- Audio quality options
- Source information

## Limitations ⚠️

- Only processes public Bandcamp tracks
- Respects Bandcamp's terms of service
- Rate limiting may apply

## Tips 💡

- Ensure all URLs are valid Bandcamp links
- Allow sufficient run time for processing multiple tracks
- Monitor your storage usage when processing many tracks

### Input Example

A full explanation of an input example in JSON.

```
{
    "links": [
        "https://emilyhenry.bandcamp.com/track/oh-no"
    ]
}
```

### Output sample

The results will be wrapped into a dataset which you can always find in the **Storage** tab. Here's an excerpt from the data you'd get if you apply the input parameters above:

And here is the same data but in JSON. You can choose in which format to download your data: JSON, JSONL, Excel spreadsheet, HTML table, CSV, or XML.

```
[
    {
        "url": "https://emilyhenry.bandcamp.com/track/oh-no",
        "result": {
            "url": "https://emilyhenry.bandcamp.com/track/oh-no",
            "title": "Oh No Emily Henry and Megan Leigh",
            "source": "bandcamp",
            "thumbnail": "https://f4.bcbits.com/img/a3238660833_10.jpg",
            "duration": 179.569,
            "medias": [
                {
                    "url": "https://t4.bcbits.com/stream/3859b34a2730fffb785337e0b62b3662/mp3-128/3595165533?p=0&ts=1738916021&t=5ef2dec262ba510dae2ce424c1d4f668dd6015ae&token=1738916021_3df514f681929e3b3034684b182cf0270c338bda",
                    "quality": "128kbps",
                    "extension": "mp3",
                    "type": "audio"
                }
            ],
            "type": "single",
            "error": false,
            "time_end": 1489
        }
    }
]
```

## Related Actors

- 🎵 [Spotify Music MP3 Downloader](https://apify.com/easyapi/spotify-music-mp3-downloader) - Download high-quality tracks from Spotify with comprehensive data retrieval.
- 🎵 [Zing MP3 Downloader](https://apify.com/easyapi/zing-mp3-downloader) - Extract high-quality audio and download links from Zing MP3 with detailed track information.
- 🎵 [Mixcloud Audio Downloader](https://apify.com/easyapi/mixcloud-audio-downloader) - Extract and download audio content from Mixcloud with high-quality streaming URLs.
- 🎵 [Spotify Songs Scraper](https://apify.com/easyapi/spotify-songs-scraper) - Extract comprehensive track information from Spotify including artist details and album info.
- 🎵 [Spotify Playlists Scraper](https://apify.com/easyapi/spotify-playlists-scraper) - Scrape Spotify playlists data with comprehensive track information.
- 🎵 [Spotify Albums Scraper](https://apify.com/easyapi/spotify-albums-scraper) - Extract detailed album data including artist details and cover art from Spotify.
- 🎵 [YouTube Music Song Scraper](https://apify.com/easyapi/youtube-music-song-scraper) - Scrape song details from YouTube Music including title, artist, and album info.
- 🎵 [YouTube Music Albums Scraper](https://apify.com/easyapi/youtube-music-albums-scraper) - Extract album data from YouTube Music including titles, artists, and playlist URLs.
- 🎵 [Shazam Songs Search Scraper](https://apify.com/easyapi/shazam-songs-search-scraper) - Get comprehensive song information from Shazam's search results.
- 📥 [All-in-One Media Downloader](https://apify.com/easyapi/all-in-one-media-downloader) - Download media from various platforms including audio content.
- 🎥 [YouTube Video and MP3 Downloader](https://apify.com/easyapi/youtube-video-and-mp3-downloader) - Download high-quality videos and audio from YouTube.
- 🎵 [SoundCloud MP3 Downloader](https://apify.com/easyapi/soundcloud-mp3-downloader) - Download high-quality tracks from SoundCloud with batch capabilities.
- 🎵 [Spotify Track Search](https://apify.com/easyapi/spotify-track-search) - Search and extract Spotify tracks data with comprehensive information.
- 🎵 [YouTube Music Artist Scraper](https://apify.com/easyapi/youtube-music-artist-scraper) - Extract artist information from YouTube Music search results.
- 🎵 [YouTube Music Profile Scraper](https://apify.com/easyapi/youtube-music-profile-scraper) - Get channel profiles and details from YouTube Music search results.