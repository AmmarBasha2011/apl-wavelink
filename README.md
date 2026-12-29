Last updated: 2026-12-18

# مكتبة wavelink للغة APL

مكتبة wavelink للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `wavelink`.

## التثبيت

```
عمار مكتبة تحميل wavelink
```

أو من داخل مشروعك:

```apl
استورد wavelink
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `wavelink`، فلازم تكون متسطبة:

```
pip install wavelink
```

## الكلمات اللي بتضيفها

**212 عنصراً عربياً** (الدوال: 202، الثوابت: 10).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `ويف_لينك_أنواع_إحصاءات_CPU_إحصاءات` | `wavelink.types.stats.CPUStats` | دالة |
| `ويف_لينك_أنواع_إحصاءات_فرام_إحصاءات` | `wavelink.types.stats.FrameStats` | دالة |
| `ويف_لينك_أنواع_إحصاءات_ميموري_إحصاءات` | `wavelink.types.stats.MemoryStats` | دالة |
| `ويف_لينك_أنواع_تراكس_بليليست_بيلود` | `wavelink.types.tracks.PlaylistPayload` | دالة |
| `ويف_لينك_أنواع_تراكس_بليليست_معلومات_بيلود` | `wavelink.types.tracks.PlaylistInfoPayload` | دالة |
| `ويف_لينك_أنواع_تراكس_تراك_بيلود` | `wavelink.types.tracks.TrackPayload` | دالة |
| `ويف_لينك_أنواع_تراكس_تراك_معلومات_بيلود` | `wavelink.types.tracks.TrackInfoPayload` | دالة |
| `ويف_لينك_أنواع_حالة_بلير_باسيك_حالة` | `wavelink.types.state.PlayerBasicState` | دالة |
| `ويف_لينك_أنواع_حالة_بلير_حالة` | `wavelink.types.state.PlayerState` | دالة |
| `ويف_لينك_أنواع_حالة_بلير_فويك_حالة` | `wavelink.types.state.PlayerVoiceState` | دالة |
| `ويف_لينك_أنواع_حالة_فويك_حالة` | `wavelink.types.state.VoiceState` | دالة |
| `ويف_لينك_أنواع_ريسبونس_إحصاءات_ريسبونس` | `wavelink.types.response.StatsResponse` | دالة |
| `ويف_لينك_أنواع_ريسبونس_بلوجين_بيلود` | `wavelink.types.response.PluginPayload` | دالة |
| `ويف_لينك_أنواع_ريسبونس_بلير_ريسبونس` | `wavelink.types.response.PlayerResponse` | دالة |
| `ويف_لينك_أنواع_ريسبونس_بليليست_لوديد_ريسبونس` | `wavelink.types.response.PlaylistLoadedResponse` | دالة |
| `ويف_لينك_أنواع_ريسبونس_تراك_لوديد_ريسبونس` | `wavelink.types.response.TrackLoadedResponse` | دالة |
| `ويف_لينك_أنواع_ريسبونس_جيت_بيلود` | `wavelink.types.response.GitPayload` | دالة |
| `ويف_لينك_أنواع_ريسبونس_حدّث_ريسبونس` | `wavelink.types.response.UpdateResponse` | دالة |
| `ويف_لينك_أنواع_ريسبونس_خطأ_ريسبونس` | `wavelink.types.response.ErrorResponse` | دالة |
| `ويف_لينك_أنواع_ريسبونس_خطأ_لوديد_ريسبونس` | `wavelink.types.response.ErrorLoadedResponse` | دالة |
| `ويف_لينك_أنواع_ريسبونس_سيرتش_لوديد_ريسبونس` | `wavelink.types.response.SearchLoadedResponse` | دالة |
| `ويف_لينك_أنواع_ريسبونس_فويك_حالة_ريسبونس` | `wavelink.types.response.VoiceStateResponse` | دالة |
| `ويف_لينك_أنواع_ريسبونس_فيرسيون_بيلود` | `wavelink.types.response.VersionPayload` | دالة |
| `ويف_لينك_أنواع_ريسبونس_لوديد_خطأ_بيلود` | `wavelink.types.response.LoadedErrorPayload` | دالة |
| `ويف_لينك_أنواع_ريسبونس_معلومات_ريسبونس` | `wavelink.types.response.InfoResponse` | دالة |
| `ويف_لينك_أنواع_ريسبونس_يمبتي_لوديد_ريسبونس` | `wavelink.types.response.EmptyLoadedResponse` | دالة |
| `ويف_لينك_أنواع_ريكويست_تراك_ريكويست` | `wavelink.types.request.TrackRequest` | دالة |
| `ويف_لينك_أنواع_ريكويست_حدّث_سيسيون_ريكويست` | `wavelink.types.request.UpdateSessionRequest` | دالة |
| `ويف_لينك_أنواع_ريكويست_فويك_ريكويست` | `wavelink.types.request.VoiceRequest` | دالة |
| `ويف_لينك_أنواع_ريكويست_يدينتيفير_ريكويست` | `wavelink.types.request.IdentifierRequest` | دالة |
| `ويف_لينك_أنواع_ريكويست_ينكوديد_تراك_ريكويست` | `wavelink.types.request.EncodedTrackRequest` | دالة |
| `ويف_لينك_أنواع_فيلتيرس_تريمولو` | `wavelink.types.filters.Tremolo` | دالة |
| `ويف_لينك_أنواع_فيلتيرس_تشانيل_ميكس` | `wavelink.types.filters.ChannelMix` | دالة |
| `ويف_لينك_أنواع_فيلتيرس_تيميسكال` | `wavelink.types.filters.Timescale` | دالة |
| `ويف_لينك_أنواع_فيلتيرس_ديستورتيون` | `wavelink.types.filters.Distortion` | دالة |
| `ويف_لينك_أنواع_فيلتيرس_روتاتيون` | `wavelink.types.filters.Rotation` | دالة |
| `ويف_لينك_أنواع_فيلتيرس_صفّي_بيلود` | `wavelink.types.filters.FilterPayload` | دالة |
| `ويف_لينك_أنواع_فيلتيرس_فيبراتو` | `wavelink.types.filters.Vibrato` | دالة |
| `ويف_لينك_أنواع_فيلتيرس_كاراوك` | `wavelink.types.filters.Karaoke` | دالة |
| `ويف_لينك_أنواع_فيلتيرس_لو_باس` | `wavelink.types.filters.LowPass` | دالة |
| `ويف_لينك_أنواع_فيلتيرس_يكواليزير` | `wavelink.types.filters.Equalizer` | دالة |
| `ويف_لينك_أنواع_ويبسوكيت_إحصاءات_OP` | `wavelink.types.websocket.StatsOP` | دالة |
| `ويف_لينك_أنواع_ويبسوكيت_بلير_حدّث_OP` | `wavelink.types.websocket.PlayerUpdateOP` | دالة |
| `ويف_لينك_أنواع_ويبسوكيت_تراك_استثناء_بيلود` | `wavelink.types.websocket.TrackExceptionPayload` | دالة |
| `ويف_لينك_أنواع_ويبسوكيت_تراك_استثناء_يفينت` | `wavelink.types.websocket.TrackExceptionEvent` | دالة |
| `ويف_لينك_أنواع_ويبسوكيت_تراك_بدء_يفينت` | `wavelink.types.websocket.TrackStartEvent` | دالة |
| `ويف_لينك_أنواع_ويبسوكيت_تراك_ستوك_يفينت` | `wavelink.types.websocket.TrackStuckEvent` | دالة |
| `ويف_لينك_أنواع_ويبسوكيت_تراك_نهاية_يفينت` | `wavelink.types.websocket.TrackEndEvent` | دالة |
| `ويف_لينك_أنواع_ويبسوكيت_ريدي_OP` | `wavelink.types.websocket.ReadyOP` | دالة |
| `ويف_لينك_أنواع_ويبسوكيت_ويبسوكيت_كلوسيد_يفينت` | `wavelink.types.websocket.WebsocketClosedEvent` | دالة |
| `ويف_لينك_الأقل_استخداماً_DLL` | `wavelink.lfu.DLL` | دالة |
| `ويف_لينك_الأقل_استخداماً_DLL_ألحق` | `wavelink.lfu.DLL.append` | دالة |
| `ويف_لينك_الأقل_استخداماً_DLL_احذف` | `wavelink.lfu.DLL.remove` | دالة |
| `ويف_لينك_الأقل_استخداماً_DLL_بوبليفت` | `wavelink.lfu.DLL.popleft` | دالة |
| `ويف_لينك_الأقل_استخداماً_DLL_نود` | `wavelink.lfu.DLLNode` | دالة |
| `ويف_لينك_الأقل_استخداماً_LFU_ذاكرة_مؤقتة` | `wavelink.lfu.LFUCache` | دالة |
| `ويف_لينك_الأقل_استخداماً_LFU_ذاكرة_مؤقتة_بوت` | `wavelink.lfu.LFUCache.put` | دالة |
| `ويف_لينك_الأقل_استخداماً_LFU_ذاكرة_مؤقتة_جلب` | `wavelink.lfu.LFUCache.get` | دالة |
| `ويف_لينك_الأقل_استخداماً_بيانات_نود` | `wavelink.lfu.DataNode` | دالة |
| `ويف_لينك_الأقل_استخداماً_كاباسيتي_زيرو` | `wavelink.lfu.CapacityZero` | دالة |
| `ويف_لينك_باكوف_باكوف` | `wavelink.backoff.Backoff` | دالة |
| `ويف_لينك_باكوف_باكوف_كالكولات` | `wavelink.backoff.Backoff.calculate` | دالة |
| `ويف_لينك_بلير_بلير` | `wavelink.player.Player` | دالة |
| `ويف_لينك_بلير_بلير_إيقاف` | `wavelink.player.Player.stop` | دالة |
| `ويف_لينك_بلير_بلير_ابحث` | `wavelink.player.Player.seek` | دالة |
| `ويف_لينك_بلير_بلير_باوس` | `wavelink.player.Player.pause` | دالة |
| `ويف_لينك_بلير_بلير_بلي` | `wavelink.player.Player.play` | دالة |
| `ويف_لينك_بلير_بلير_ديسكونيكت` | `wavelink.player.Player.disconnect` | دالة |
| `ويف_لينك_بلير_بلير_سكيب` | `wavelink.player.Player.skip` | دالة |
| `ويف_لينك_بلير_بلير_سويتش_نود` | `wavelink.player.Player.switch_node` | دالة |
| `ويف_لينك_بلير_بلير_ضبط_فولوم` | `wavelink.player.Player.set_volume` | دالة |
| `ويف_لينك_بلير_بلير_ضبط_فيلتيرس` | `wavelink.player.Player.set_filters` | دالة |
| `ويف_لينك_بلير_بلير_عند_فويك_حالة_حدّث` | `wavelink.player.Player.on_voice_state_update` | دالة |
| `ويف_لينك_بلير_بلير_عند_فويك_سيرفير_حدّث` | `wavelink.player.Player.on_voice_server_update` | دالة |
| `ويف_لينك_بلير_بلير_كونيكت` | `wavelink.player.Player.connect` | دالة |
| `ويف_لينك_بلير_بلير_موف_إلى` | `wavelink.player.Player.move_to` | دالة |
| `ويف_لينك_بيلودس_إحصاءات_ريسبونس_بيلود` | `wavelink.payloads.StatsResponsePayload` | دالة |
| `ويف_لينك_بيلودس_إحصاءات_يفينت_CPU` | `wavelink.payloads.StatsEventCPU` | دالة |
| `ويف_لينك_بيلودس_إحصاءات_يفينت_بيلود` | `wavelink.payloads.StatsEventPayload` | دالة |
| `ويف_لينك_بيلودس_إحصاءات_يفينت_فراميس` | `wavelink.payloads.StatsEventFrames` | دالة |
| `ويف_لينك_بيلودس_إحصاءات_يفينت_ميموري` | `wavelink.payloads.StatsEventMemory` | دالة |
| `ويف_لينك_بيلودس_بلوجين_ريسبونس_بيلود` | `wavelink.payloads.PluginResponsePayload` | دالة |
| `ويف_لينك_بيلودس_بلير_حالة_بيلود` | `wavelink.payloads.PlayerStatePayload` | دالة |
| `ويف_لينك_بيلودس_بلير_حدّث_يفينت_بيلود` | `wavelink.payloads.PlayerUpdateEventPayload` | دالة |
| `ويف_لينك_بيلودس_بلير_ريسبونس_بيلود` | `wavelink.payloads.PlayerResponsePayload` | دالة |
| `ويف_لينك_بيلودس_تراك_استثناء_يفينت_بيلود` | `wavelink.payloads.TrackExceptionEventPayload` | دالة |
| `ويف_لينك_بيلودس_تراك_بدء_يفينت_بيلود` | `wavelink.payloads.TrackStartEventPayload` | دالة |
| `ويف_لينك_بيلودس_تراك_ستوك_يفينت_بيلود` | `wavelink.payloads.TrackStuckEventPayload` | دالة |
| `ويف_لينك_بيلودس_تراك_نهاية_يفينت_بيلود` | `wavelink.payloads.TrackEndEventPayload` | دالة |
| `ويف_لينك_بيلودس_جيت_ريسبونس_بيلود` | `wavelink.payloads.GitResponsePayload` | دالة |
| `ويف_لينك_بيلودس_فويك_حالة_بيلود` | `wavelink.payloads.VoiceStatePayload` | دالة |
| `ويف_لينك_بيلودس_فيرسيون_ريسبونس_بيلود` | `wavelink.payloads.VersionResponsePayload` | دالة |
| `ويف_لينك_بيلودس_معلومات_ريسبونس_بيلود` | `wavelink.payloads.InfoResponsePayload` | دالة |
| `ويف_لينك_بيلودس_نود_ديسكونيكتيد_يفينت_بيلود` | `wavelink.payloads.NodeDisconnectedEventPayload` | دالة |
| `ويف_لينك_بيلودس_نود_ريدي_يفينت_بيلود` | `wavelink.payloads.NodeReadyEventPayload` | دالة |
| `ويف_لينك_بيلودس_ويبسوكيت_كلوسيد_يفينت_بيلود` | `wavelink.payloads.WebsocketClosedEventPayload` | دالة |
| `ويف_لينك_بيلودس_يكسترا_يفينت_بيلود` | `wavelink.payloads.ExtraEventPayload` | دالة |
| `ويف_لينك_تراكس_ارتيست` | `wavelink.tracks.Artist` | دالة |
| `ويف_لينك_تراكس_البوم` | `wavelink.tracks.Album` | دالة |
| `ويف_لينك_تراكس_بليابل` | `wavelink.tracks.Playable` | دالة |
| `ويف_لينك_تراكس_بليابل_سيرتش` | `wavelink.tracks.Playable.search` | دالة |
| `ويف_لينك_تراكس_بليليست` | `wavelink.tracks.Playlist` | دالة |
| `ويف_لينك_تراكس_بليليست_اسحب` | `wavelink.tracks.Playlist.pop` | دالة |
| `ويف_لينك_تراكس_بليليست_تراك_يكستراس` | `wavelink.tracks.Playlist.track_extras` | دالة |
| `ويف_لينك_تراكس_بليليست_معلومات` | `wavelink.tracks.PlaylistInfo` | دالة |
| `ويف_لينك_فيلتيرس_بلوجين_فيلتيرس` | `wavelink.filters.PluginFilters` | دالة |
| `ويف_لينك_فيلتيرس_بلوجين_فيلتيرس_ريسيت` | `wavelink.filters.PluginFilters.reset` | دالة |
| `ويف_لينك_فيلتيرس_بلوجين_فيلتيرس_ضبط` | `wavelink.filters.PluginFilters.set` | دالة |
| `ويف_لينك_فيلتيرس_تريمولو` | `wavelink.filters.Tremolo` | دالة |
| `ويف_لينك_فيلتيرس_تريمولو_ريسيت` | `wavelink.filters.Tremolo.reset` | دالة |
| `ويف_لينك_فيلتيرس_تريمولو_ضبط` | `wavelink.filters.Tremolo.set` | دالة |
| `ويف_لينك_فيلتيرس_تشانيل_ميكس` | `wavelink.filters.ChannelMix` | دالة |
| `ويف_لينك_فيلتيرس_تشانيل_ميكس_خيارات` | `wavelink.filters.ChannelMixOptions` | دالة |
| `ويف_لينك_فيلتيرس_تشانيل_ميكس_ريسيت` | `wavelink.filters.ChannelMix.reset` | دالة |
| `ويف_لينك_فيلتيرس_تشانيل_ميكس_ضبط` | `wavelink.filters.ChannelMix.set` | دالة |
| `ويف_لينك_فيلتيرس_تيميسكال` | `wavelink.filters.Timescale` | دالة |
| `ويف_لينك_فيلتيرس_تيميسكال_ريسيت` | `wavelink.filters.Timescale.reset` | دالة |
| `ويف_لينك_فيلتيرس_تيميسكال_ضبط` | `wavelink.filters.Timescale.set` | دالة |
| `ويف_لينك_فيلتيرس_ديستورتيون` | `wavelink.filters.Distortion` | دالة |
| `ويف_لينك_فيلتيرس_ديستورتيون_خيارات` | `wavelink.filters.DistortionOptions` | دالة |
| `ويف_لينك_فيلتيرس_ديستورتيون_ريسيت` | `wavelink.filters.Distortion.reset` | دالة |
| `ويف_لينك_فيلتيرس_ديستورتيون_ضبط` | `wavelink.filters.Distortion.set` | دالة |
| `ويف_لينك_فيلتيرس_روتاتيون` | `wavelink.filters.Rotation` | دالة |
| `ويف_لينك_فيلتيرس_روتاتيون_خيارات` | `wavelink.filters.RotationOptions` | دالة |
| `ويف_لينك_فيلتيرس_روتاتيون_ريسيت` | `wavelink.filters.Rotation.reset` | دالة |
| `ويف_لينك_فيلتيرس_روتاتيون_ضبط` | `wavelink.filters.Rotation.set` | دالة |
| `ويف_لينك_فيلتيرس_فيبراتو` | `wavelink.filters.Vibrato` | دالة |
| `ويف_لينك_فيلتيرس_فيبراتو_ريسيت` | `wavelink.filters.Vibrato.reset` | دالة |
| `ويف_لينك_فيلتيرس_فيبراتو_ضبط` | `wavelink.filters.Vibrato.set` | دالة |
| `ويف_لينك_فيلتيرس_فيلتيرس` | `wavelink.filters.Filters` | دالة |
| `ويف_لينك_فيلتيرس_فيلتيرس_خيارات` | `wavelink.filters.FiltersOptions` | دالة |
| `ويف_لينك_فيلتيرس_فيلتيرس_ريسيت` | `wavelink.filters.Filters.reset` | دالة |
| `ويف_لينك_فيلتيرس_فيلتيرس_ضبط_فيلتيرس` | `wavelink.filters.Filters.set_filters` | دالة |
| `ويف_لينك_فيلتيرس_فيلتيرس_فروم_فيلتيرس` | `wavelink.filters.Filters.from_filters` | دالة |
| `ويف_لينك_فيلتيرس_كاراوك` | `wavelink.filters.Karaoke` | دالة |
| `ويف_لينك_فيلتيرس_كاراوك_خيارات` | `wavelink.filters.KaraokeOptions` | دالة |
| `ويف_لينك_فيلتيرس_كاراوك_ريسيت` | `wavelink.filters.Karaoke.reset` | دالة |
| `ويف_لينك_فيلتيرس_كاراوك_ضبط` | `wavelink.filters.Karaoke.set` | دالة |
| `ويف_لينك_فيلتيرس_لو_باس` | `wavelink.filters.LowPass` | دالة |
| `ويف_لينك_فيلتيرس_لو_باس_ريسيت` | `wavelink.filters.LowPass.reset` | دالة |
| `ويف_لينك_فيلتيرس_لو_باس_ضبط` | `wavelink.filters.LowPass.set` | دالة |
| `ويف_لينك_فيلتيرس_يكواليزير` | `wavelink.filters.Equalizer` | دالة |
| `ويف_لينك_فيلتيرس_يكواليزير_خيارات` | `wavelink.filters.EqualizerOptions` | دالة |
| `ويف_لينك_فيلتيرس_يكواليزير_ريسيت` | `wavelink.filters.Equalizer.reset` | دالة |
| `ويف_لينك_فيلتيرس_يكواليزير_ضبط` | `wavelink.filters.Equalizer.set` | دالة |
| `ويف_لينك_كويوي_كويوي` | `wavelink.queue.Queue` | دالة |
| `ويف_لينك_كويوي_كويوي_احذف` | `wavelink.queue.Queue.delete` | دالة |
| `ويف_لينك_كويوي_كويوي_احذف_2` | `wavelink.queue.Queue.remove` | دالة |
| `ويف_لينك_كويوي_كويوي_اطّلع` | `wavelink.queue.Queue.peek` | دالة |
| `ويف_لينك_كويوي_كويوي_امسح` | `wavelink.queue.Queue.clear` | دالة |
| `ويف_لينك_كويوي_كويوي_انسخ` | `wavelink.queue.Queue.copy` | دالة |
| `ويف_لينك_كويوي_كويوي_بوت` | `wavelink.queue.Queue.put` | دالة |
| `ويف_لينك_كويوي_كويوي_بوت_انتظار` | `wavelink.queue.Queue.put_wait` | دالة |
| `ويف_لينك_كويوي_كويوي_بوت_عند` | `wavelink.queue.Queue.put_at` | دالة |
| `ويف_لينك_كويوي_كويوي_جلب` | `wavelink.queue.Queue.get` | دالة |
| `ويف_لينك_كويوي_كويوي_جلب_انتظار` | `wavelink.queue.Queue.get_wait` | دالة |
| `ويف_لينك_كويوي_كويوي_جلب_عند` | `wavelink.queue.Queue.get_at` | دالة |
| `ويف_لينك_كويوي_كويوي_ريسيت` | `wavelink.queue.Queue.reset` | دالة |
| `ويف_لينك_كويوي_كويوي_سواب` | `wavelink.queue.Queue.swap` | دالة |
| `ويف_لينك_كويوي_كويوي_شوفل` | `wavelink.queue.Queue.shuffle` | دالة |
| `ويف_لينك_كويوي_كويوي_فهرس` | `wavelink.queue.Queue.index` | دالة |
| `ويف_لينك_نود_بول` | `wavelink.node.Pool` | دالة |
| `ويف_لينك_نود_بول_أغلق` | `wavelink.node.Pool.close` | دالة |
| `ويف_لينك_نود_بول_جلب_نود` | `wavelink.node.Pool.get_node` | دالة |
| `ويف_لينك_نود_بول_ذاكرة_مؤقتة` | `wavelink.node.Pool.cache` | دالة |
| `ويف_لينك_نود_بول_ريكونيكت` | `wavelink.node.Pool.reconnect` | دالة |
| `ويف_لينك_نود_بول_فيتش_تراكس` | `wavelink.node.Pool.fetch_tracks` | دالة |
| `ويف_لينك_نود_بول_كونيكت` | `wavelink.node.Pool.connect` | دالة |
| `ويف_لينك_نود_بول_يملك_ذاكرة_مؤقتة` | `wavelink.node.Pool.has_cache` | دالة |
| `ويف_لينك_نود_نود` | `wavelink.node.Node` | دالة |
| `ويف_لينك_نود_نود_أغلق` | `wavelink.node.Node.close` | دالة |
| `ويف_لينك_نود_نود_جلب_بلير` | `wavelink.node.Node.get_player` | دالة |
| `ويف_لينك_نود_نود_سيند` | `wavelink.node.Node.send` | دالة |
| `ويف_لينك_نود_نود_فيتش_إحصاءات` | `wavelink.node.Node.fetch_stats` | دالة |
| `ويف_لينك_نود_نود_فيتش_بلير_معلومات` | `wavelink.node.Node.fetch_player_info` | دالة |
| `ويف_لينك_نود_نود_فيتش_بليرس` | `wavelink.node.Node.fetch_players` | دالة |
| `ويف_لينك_نود_نود_فيتش_فيرسيون` | `wavelink.node.Node.fetch_version` | دالة |
| `ويف_لينك_نود_نود_فيتش_معلومات` | `wavelink.node.Node.fetch_info` | دالة |
| `ويف_لينك_وتيلس_ناميسباك` | `wavelink.utils.Namespace` | دالة |
| `ويف_لينك_وتيلس_يكستراس_ناميسباك` | `wavelink.utils.ExtrasNamespace` | دالة |
| `ويف_لينك_ويبسوكيت_ويبسوكيت` | `wavelink.websocket.Websocket` | دالة |
| `ويف_لينك_ويبسوكيت_ويبسوكيت_جلب_بلير` | `wavelink.websocket.Websocket.get_player` | دالة |
| `ويف_لينك_ويبسوكيت_ويبسوكيت_ديسباتش` | `wavelink.websocket.Websocket.dispatch` | دالة |
| `ويف_لينك_ويبسوكيت_ويبسوكيت_كلينوب` | `wavelink.websocket.Websocket.cleanup` | دالة |
| `ويف_لينك_ويبسوكيت_ويبسوكيت_كونيكت` | `wavelink.websocket.Websocket.connect` | دالة |
| `ويف_لينك_ويبسوكيت_ويبسوكيت_كيب_اليف` | `wavelink.websocket.Websocket.keep_alive` | دالة |
| `ويف_لينك_ويبسوكيت_ويبسوكيت_هل_كونيكتيد` | `wavelink.websocket.Websocket.is_connected` | دالة |
| `ويف_لينك_يكسيبتيونس_اوثوريزاتيون_فيليد_استثناء` | `wavelink.exceptions.AuthorizationFailedException` | دالة |
| `ويف_لينك_يكسيبتيونس_تشانيل_مهلة_استثناء` | `wavelink.exceptions.ChannelTimeoutException` | دالة |
| `ويف_لينك_يكسيبتيونس_كويوي_يمبتي` | `wavelink.exceptions.QueueEmpty` | دالة |
| `ويف_لينك_يكسيبتيونس_لافالينك_استثناء` | `wavelink.exceptions.LavalinkException` | دالة |
| `ويف_لينك_يكسيبتيونس_لافالينك_حمّل_استثناء` | `wavelink.exceptions.LavalinkLoadException` | دالة |
| `ويف_لينك_يكسيبتيونس_نود_استثناء` | `wavelink.exceptions.NodeException` | دالة |
| `ويف_لينك_يكسيبتيونس_وافيلينك_استثناء` | `wavelink.exceptions.WavelinkException` | دالة |
| `ويف_لينك_يكسيبتيونس_ينفاليد_تشانيل_حالة_استثناء` | `wavelink.exceptions.InvalidChannelStateException` | دالة |
| `ويف_لينك_يكسيبتيونس_ينفاليد_كلينت_استثناء` | `wavelink.exceptions.InvalidClientException` | دالة |
| `ويف_لينك_يكسيبتيونس_ينفاليد_نود_استثناء` | `wavelink.exceptions.InvalidNodeException` | دالة |
| `ويف_لينك_ينومس_اوتو_بلي_نمط` | `wavelink.enums.AutoPlayMode` | دالة |
| `ويف_لينك_ينومس_تراك_ساورك` | `wavelink.enums.TrackSource` | دالة |
| `ويف_لينك_ينومس_ديسكورد_فويك_أغلق_نوع` | `wavelink.enums.DiscordVoiceCloseType` | دالة |
| `ويف_لينك_ينومس_كويوي_نمط` | `wavelink.enums.QueueMode` | دالة |
| `ويف_لينك_ينومس_نود_ستاتوس` | `wavelink.enums.NodeStatus` | دالة |
| `ويف_لينك_أنواع_ريكويست_TYPE_تشيكينج` | `wavelink.types.request.TYPE_CHECKING` | ثابت |
| `ويف_لينك_أنواع_ويبسوكيت_TYPE_تشيكينج` | `wavelink.types.websocket.TYPE_CHECKING` | ثابت |
| `ويف_لينك_باكوف_TYPE_تشيكينج` | `wavelink.backoff.TYPE_CHECKING` | ثابت |
| `ويف_لينك_بلير_TYPE_تشيكينج` | `wavelink.player.TYPE_CHECKING` | ثابت |
| `ويف_لينك_بيلودس_TYPE_تشيكينج` | `wavelink.payloads.TYPE_CHECKING` | ثابت |
| `ويف_لينك_تراكس_TYPE_تشيكينج` | `wavelink.tracks.TYPE_CHECKING` | ثابت |
| `ويف_لينك_فيلتيرس_TYPE_تشيكينج` | `wavelink.filters.TYPE_CHECKING` | ثابت |
| `ويف_لينك_نود_TYPE_تشيكينج` | `wavelink.node.TYPE_CHECKING` | ثابت |
| `ويف_لينك_ويبسوكيت_TYPE_تشيكينج` | `wavelink.websocket.TYPE_CHECKING` | ثابت |
| `ويف_لينك_يكسيبتيونس_TYPE_تشيكينج` | `wavelink.exceptions.TYPE_CHECKING` | ثابت |
