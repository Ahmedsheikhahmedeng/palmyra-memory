# Memory of Palmyra · ذاكرة تدمر

**An interactive walk through ancient Palmyra, Syria**  
[Explore the live tour](https://ahmedsheikhahmedeng.github.io/palmyra-memory/) · [Open the stories](https://ahmedsheikhahmedeng.github.io/palmyra-memory/#stories) · [Ahmed Sheikh Ahmed](https://github.com/Ahmedsheikhahmedeng)

[![The Monumental Arch at night frames a portrait of Zenobia made from sand](preview/cover.jpg)](https://ahmedsheikhahmedeng.github.io/palmyra-memory/)

I wanted visitors to choose their own pace through the city. Scroll under the Monumental Arch, pause beside the columns, then scroll back to inspect a detail. The map, the Arabic text and the sound of footsteps all follow your position.

**My work** · Interaction design, Arabic right-to-left layout, front-end development, video playback, real-time graphics and sound integration.

**Built with** · JavaScript, WebGL 2, Canvas, Web Audio, HTML and CSS. The film production pipeline uses Python and FFmpeg.

## A short route through the project

1. **Walk the street.** Scroll or swipe up. Select the second landmark, شارع الأعمدة, to jump to the colonnade.
2. **Examine the architecture.** Open المجسّم الرملي and drag the columns to rotate them. The grains scatter under the pointer and settle back into place.
3. **Return to the same spot.** Close the exhibit and open the journal from the upper left. Turn the pages to explore six landmarks and nine stories.

| The walking view | The illustrated journal |
| --- | --- |
| ![Street view with a compass and Arabic directions](preview/walk.jpg) | ![A fold-out map and the index of the journal](preview/journal.jpg) |

## Engineering the walk

The hardest transition is the one a visitor can interrupt halfway through. The cover and the first video frame share a camera position. One timeline drives both scrolling and playback, so the visitor can take control of the film without losing their place.

On a phone, a quick swipe can skip several scenes before a single download finishes. I split the film into **19 clips** in two resolutions and cancelled unused requests. In a simulated rapid-navigation test, the number of downloads left in progress dropped **from five to one**. The player also reuses clips across the walk and the story reader.

The stone passage changes what visitors hear. Nine footstep samples alternate with camera motion, and reflections grow stronger as the walls close in. Switching tabs stops the audio. Reduced-motion mode keeps landmark navigation available with still images.

![The interactive sand model of the colonnade beside its Arabic history](preview/model.jpg)

<div dir="rtl">

## ذاكرة تدمر

تبدأ الرحلة من قوس النصر وتنتهي عند المسرح الروماني. يتحكّم الزائر بالمشي عبر التمرير، ويتتبّع موقعه على الخريطة، ويتوقّف عند أيّ محطّة لقراءة حكايتها أو استكشاف مجسّماتها وصورها الأرشيفية.

صمّمت الواجهة بالعربية من اليمين إلى اليسار، وربطت حركة الكاميرا باتجاه البوصلة ووقع الخطوات. يمكن تغيير الإضاءة بين الصباح والنهار والليل مع الاحتفاظ بالموقع نفسه. مشهد زنوبيا الختامي تصوّر فنّي لأمسية في المسرح.

[ابدأ الجولة](https://ahmedsheikhahmedeng.github.io/palmyra-memory/) · [اقرأ الحكايات](https://ahmedsheikhahmedeng.github.io/palmyra-memory/#stories)

</div>

## Project access

This repository presents the project for portfolio review. The development source and production files are private. Please contact [Ahmed Sheikh Ahmed](https://github.com/Ahmedsheikhahmedeng) before reusing original work. Archival images retain their individual credits and licenses in the tour.
