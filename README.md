# فرنساوي بالصوت

تدريب على فرنساوي تالتة ثانوي. اسمع الجُمل بنطق بطيء، شوف معناها بالمصري، وراجع فهمك من غير ما تكتب. شغّال من غير إنترنت ومن غير حساب. التقدّم بيتحفظ على الموبايل نفسه.

نسخة أولى، فيها درسين: الرياضة والهوايات، وشنطة التمرين (الملكية بـ `mon` و`ma` و`mes`). الأمثلة أصلية ومش منقولة من كتاب المدرسة؛ مش منهج كامل.

## Build the preview APK

Extract `1-source.tar.gz`, then run `bash build.sh` with JDK 17, Node.js, Python 3, and Android SDK platform + build-tools 34.0.0. GitHub Actions builds an installable preview under Releases. Android 8.0 and up.

This preview uses an Android signing key generated per build environment and reused by CI when its cache is available. Keep the same key for updates; if a later preview has a different signature, installing it requires uninstalling the old preview first, which clears on-device progress. No analytics, login or network permission.

## Speech attribution

Bundled clips are synthetic speech from the Piper French `fr_FR-siwis-medium` voice. See the [model card](https://huggingface.co/rhasspy/piper-voices/blob/main/fr/fr_FR/siwis/medium/MODEL_CARD), [SIWIS French Speech Synthesis Database](https://datashare.ed.ac.uk/handle/10283/2353) (CC BY 4.0), and [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The transcripts are original and were synthesized, given a short fade-in and encoded as MP3; no original dataset recordings or model weights are bundled.
