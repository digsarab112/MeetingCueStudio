# Meeting Cue Studio 4.4.1

[**Download the Windows installer**](https://raw.githubusercontent.com/digsarab112/MeetingCueStudio/71d260b201b35eb8e10e88d29488dda2268dfebf/MeetingCueStudio-Setup.exe) · [SHA-256](https://raw.githubusercontent.com/digsarab112/MeetingCueStudio/71d260b201b35eb8e10e88d29488dda2268dfebf/MeetingCueStudio-Setup.sha256) · [Releases](https://github.com/digsarab112/MeetingCueStudio/releases)

Meeting Cue Studio combines a presentation reader with live questions and suggested answers. You can use your slides or speech, a reference document, or both. The interface is available in English and Russian.

**English website meetings in 4.4.1** · Choose **RWI Basketball** beside **Session files**. Studio listens for English questions and suggests short English replies for the website developer. **Preview reader** opens 17 topics offline. The snapshot covers registration, pricing, schedules, tournaments and questions for the club. Check details before a meeting. **Edit brief** saves changes locally. **Use my files** brings back your documents and regular language settings.

**Answers from your slides** · Studio can use the text of your slides or speech to answer questions. For a simple question like “How many people took part?” a few words can be enough, such as “24 students.” The microphone button stays visibly pressed while you hold it or your chosen key.

**Moving the window** · Drag the CUE header to move the reader or Q&A window without opening Windows Snap layouts. The pointer stays an arrow. Studio leaves your Windows mouse settings unchanged.

**Manual scrolling** · The reader stays still when you open it or switch back. Drag the text, use the mouse wheel or trackpad, or click **↑** and **↓** to move one line at a time. Choose **Auto** or press **F7** only if you want automatic scrolling. Moving the text yourself stops it.

## Write your speech and repeat a question

**Write my speech** opens a blank page. Type or paste what you want to say. Use **+ Slide** to mark a slide or write continuously. Click **Save for reader** or press **Ctrl + S** to save a local copy. Use **Edit script** to revise an existing text. **Preview reader** lets you rehearse offline without a key or a microphone. The original presentation stays unchanged.

**Repeat a question by voice** lets you choose a shortcut before the session. The default is **F8**. You can also choose **Button only**.

1. During a live session, hold your key or the on-screen microphone button. The button stays visibly pressed while the microphone opens and records.
2. Wait for **Mic on**, then repeat the question in your own words. Keep holding the key or button while you speak.
3. Release when you finish. The button lifts and microphone capture stops immediately. Studio sends the recording to OpenAI for transcription and a suggested answer, restores the previous meeting audio state and shows the answer in Q&A.

Keep the question under 45 seconds. Silence and takes that reach the time limit are discarded. If the microphone is unavailable, check Windows microphone permissions or type the question and press Enter. Use your view shortcut (**F6** by default) to return to your place in the reader.

Studio does not control your meeting app’s microphone. Other participants can hear you if that app is unmuted.

## Updating and recovering audio

**Install 4.4.1 manually.** Close Studio, download the installer above and run it once. Your settings, files and saved API key stay on your PC. **Check for updates** uses the signed update channel, which does not offer this manual release.

**Google Meet** · Choose the browser running the call, for example Chrome. A different app such as Telegram only hears calls inside that app. With **All system audio**, Studio can follow an active playback device if the original stream is silent. This mode can include unrelated audio. In other modes, Studio suggests an active output and lets you confirm the change.

**No audio?** Play sound in the meeting app, click **Test audio** and watch the meter. Choose **Compatibility** for the default Windows output or select the headphones or speakers used by the call. In a live session, click **Audio** or **Choose audio** to change the source without losing earlier answers. If a specific app closes, select the reopened app.

Compatibility and named outputs include all applications playing through that output. Mute unrelated sources first. Meeting audio capture and **Test audio** do not turn on the microphone. Some Windows versions offer only output capture for meeting audio.

**Short answers** · For a name, number or date, Studio aims to give just the requested fact. Questions that need an explanation get a short, plain-language answer. Follow-ups focus on the new point. **Models, answer length and reading speed → Answer length** sets an upper limit. New installations default to two sentences. Upgrading keeps your saved limit.

## Windows · x64

1. Run **MeetingCueStudio-Setup.exe**. It installs for your Windows account, adds Desktop and Start menu shortcuts and includes the .NET desktop runtime. This build has no Authenticode signature. Windows may display an unknown publisher warning. Compare the installer’s SHA-256 with the checksum linked above before running it.
2. Select **English** or **Русский** at the top right. For live answers, add your own [OpenAI project key](https://platform.openai.com/api-keys) once. A funded API account is required. Model access and usage charges depend on your project. Reader preview and the local sound check work offline.
3. For live answers, choose **RWI Basketball** or select your presentation or script, your reference document, or both. Studio supports DOCX, TXT, MD and PPTX directly. Searchable PDFs require a separate Python installation with PyMuPDF. In a script file, put slide markers such as `— 01 —` on separate lines.
4. Choose a playback source. Set question and answer languages in file mode. The RWI session uses English for both. Get permission before listening. Audio from other tabs of the chosen app can be included. Share only your presentation window. Windows capture exclusion is not guaranteed on all conferencing software.
5. Start listening. Automatic mode waits for a completed question. **F2** requests or reveals an answer, **F6** switches views and **F7** pauses or resumes the reader. Hold **F8** to repeat a question. Exit the session to release these shortcuts. Check important details against the original document.

**What stays on this PC** · Writing, saving and previewing a script work locally. Studio stores your key in Windows Credential Manager and reuses it automatically. The installer contains no shared account, personal files or API credits.

**What goes to OpenAI** · During a live session, Studio sends selected meeting audio, questions, a short conversation history and relevant excerpts from the presentation, script or reference document you selected directly to OpenAI. In the RWI session, Studio uses the website brief or your edited copy and keeps your usual documents separate. Audio from questions you repeat with the microphone is also sent to OpenAI.

## Русский

[**Скачать установщик для Windows**](https://raw.githubusercontent.com/digsarab112/MeetingCueStudio/71d260b201b35eb8e10e88d29488dda2268dfebf/MeetingCueStudio-Setup.exe)

**Встречи на английском в 4.4.1** · Нажмите **RWI Basketball** рядом с заголовком **Файлы сеанса**. Studio распознаёт вопросы на английском и предлагает короткие ответы на английском от лица разработчика сайта. В суфлёре доступны 17 тем, включая регистрацию, цены, расписание, турниры и вопросы для клуба. Перед встречей проверьте актуальность данных. Нажмите **Изменить заметки**, чтобы сохранить правки локально. Кнопка **Мои файлы** возвращает документы и обычные настройки языков.

**Ответы по слайдам** · Studio использует для ответов текст слайдов или вашей речи. На простой вопрос «Сколько человек участвовало?» достаточно ответить «24 студента». Кнопка микрофона выглядит нажатой, пока вы удерживаете её или выбранную клавишу.

**Перемещение окна** · Перетаскивайте окно за заголовок CUE. При перемещении суфлёра или окна вопросов панель макетов Windows не открывается. Указатель остаётся обычной стрелкой. Настройки мыши в Windows не меняются.

**Ручная прокрутка** · Когда вы открываете суфлёр или возвращаетесь к нему, текст остаётся на месте. Перетаскивайте текст, используйте колесо мыши или тачпад. Кнопки **↑** и **↓** сдвигают текст на одну строку. Для автоматической прокрутки нажмите **Авто** или **F7**. Прокрутка вручную отключает автоматическую.

Нажмите **Написать речь**, чтобы открыть пустую страницу. Введите или вставьте свой текст. Пишите подряд или разделите речь на части кнопкой **+ Слайд**. Нажмите **Сохранить для суфлёра** или **Ctrl + S**, чтобы сохранить копию на компьютере. Для правки откройте **Изменить текст**. Для репетиции нажмите **Проверить суфлёр**. Интернет, ключ API и микрофон не нужны. Исходная презентация останется без изменений.

В разделе **Повторить вопрос голосом** выберите удобную клавишу до начала сеанса. По умолчанию это **F8**. Можно выбрать **Только кнопка**.

1. Во время сеанса нажмите и удерживайте клавишу или кнопку микрофона на экране. Кнопка выглядит нажатой, пока микрофон включается и идёт запись.
2. Дождитесь надписи **Микрофон вкл.** и повторите вопрос своими словами, продолжая удерживать клавишу или кнопку.
3. Закончив вопрос, отпустите клавишу или кнопку. Кнопка сразу вернётся в исходное положение, а запись остановится. Studio отправит запись в OpenAI для распознавания и подготовки ответа, восстановит прежний режим прослушивания и покажет ответ в окне вопросов.

Повторите вопрос меньше чем за 45 секунд. Программа не отправляет тишину и записи, достигшие лимита. Если микрофон недоступен, проверьте разрешения Windows или введите вопрос вручную и нажмите Enter. Чтобы вернуться к тому же месту в тексте, нажмите клавишу переключения окон (по умолчанию **F6**).

Программа не управляет микрофоном в приложении для звонков. Если он там включён, участники встречи могут вас слышать.

**Установите 4.4.1 вручную.** Закройте Studio, скачайте установщик по ссылке выше и запустите его один раз. Настройки, документы и сохранённый ключ API останутся на месте. Кнопка **Проверить обновления** показывает только выпуски с подписанными сведениями. Версия 4.4.1 доступна по прямой ссылке.

**Google Meet** · Выберите браузер со звонком, например Chrome. Если выбран Telegram, слышно только это приложение. В режиме **Весь звук ПК** программа может автоматически переключиться на активный выход при отсутствии сигнала. В этом режиме могут быть слышны посторонние звуки. В остальных режимах программа предложит выход и дождётся вашего подтверждения.

**Нет звука?** Включите звук встречи, нажмите **Тест звука** и проверьте индикатор. Выберите **Совместимость** для основного выхода Windows или укажите нужные наушники либо динамики. Во время встречи нажмите **Звук** или **Выбрать звук** и смените источник. История ответов сохранится.

В режиме совместимости и при выборе конкретного выхода слышны все приложения на этом выходе. Заранее отключите посторонние звуки. При прослушивании встречи и проверке звука микрофон автоматически не включается.

**Короткие ответы** · Если спрашивают имя, число или дату, Studio старается назвать только нужный факт. Если требуется объяснение, программа отвечает коротко и простыми словами. При уточнении она сразу переходит к новой детали. В разделе **Модели, длина ответа и скорость чтения → Длина ответа** задаётся верхний предел. При первой установке он равен двум предложениям. При обновлении ваш выбор сохранится.

1. Запустите **MeetingCueStudio-Setup.exe**. Среда .NET включена. Программа добавит ярлыки на рабочий стол и в меню «Пуск». Установщик без подписи Authenticode, поэтому Windows может показать предупреждение. Перед запуском проверьте источник и контрольную сумму SHA-256 по ссылке в начале страницы.
2. Для ответов добавьте свой [ключ OpenAI API](https://platform.openai.com/api-keys) один раз. Расходы оплачиваются с баланса вашего проекта. Ключ сохраняется в диспетчере учётных данных Windows. Для просмотра текста и проверки звука ключ не нужен.
3. Выберите **RWI Basketball** или подключите свои материалы. Можно использовать презентацию, текст выступления, работу или сочетание источников. Поддерживаются DOCX, TXT, MD и PPTX. Для текстовых PDF нужны Python и PyMuPDF. В файле с текстом выступления укажите номер каждого слайда на отдельной строке, например `— 01 —`.
4. Выберите приложение со звуком. В режиме файлов задайте языки вопросов и ответов. В режиме RWI для обоих используется английский. Получите согласие участников. Могут быть слышны другие вкладки того же браузера. Показывайте только окно презентации.
5. Ответы появляются автоматически. **F2** запрашивает или показывает ответ, **F6** переключает текст и вопросы, **F7** останавливает и возобновляет прокрутку. Чтобы повторить вопрос своим голосом, удерживайте **F8**. Проверяйте важные факты по оригиналу.

**На компьютере** · Написание, сохранение и предварительный просмотр текста работают локально. Studio хранит ключ в диспетчере учётных данных Windows и автоматически использует его при следующем запуске.

**Что отправляется в OpenAI** · Во время сеанса Studio передаёт напрямую в OpenAI звук из выбранного источника, вопросы, часть предыдущего диалога и подходящие фрагменты выбранной презентации, текста выступления или работы. В режиме RWI программа использует заметки о сайте или вашу редакцию. Обычные документы остаются отдельно. Записи вопросов, которые вы повторяете через микрофон, также отправляются в OpenAI.
