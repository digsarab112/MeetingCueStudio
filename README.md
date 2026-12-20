# Meeting Cue Studio 4.3.1

[**Download the Windows installer**](https://github.com/digsarab112/MeetingCueStudio/releases/latest/download/MeetingCueStudio-Setup.exe) · [Releases and checksums](https://github.com/digsarab112/MeetingCueStudio/releases/latest)

Meeting Cue Studio combines a scrolling reader with live questions and suggested answers based on a document you choose. The interface is available in English and Russian.

**New in 4.3.1** · Studio now keeps the standard arrow pointer over its controls and while you drag the window. Your Windows mouse settings stay unchanged.

**Manual scrolling** · The reader stays still when you open it or switch back. Drag the text, use the mouse wheel or trackpad, or click **↑** and **↓** to move one line at a time. Choose **Auto** or press **F7** only if you want automatic scrolling. Moving the text yourself stops it.

## Write your speech and repeat a question

**Write my speech** opens a blank page. Type or paste what you want to say. Use **+ Slide** to mark a slide or write continuously. Click **Save for reader** or press **Ctrl + S** to save a local copy. Use **Edit script** to revise an existing text. **Preview reader** lets you rehearse offline without a key or a microphone. The original presentation stays unchanged.

**Repeat a question by voice** lets you choose a shortcut before the session. The default is **F8**. You can also choose **Button only**. During a live session, hold your key or the microphone button, repeat the question and release. Studio uses the Windows microphone only while you hold the control. When you release it, microphone capture stops and Studio sends the spoken question to OpenAI for transcription and a suggested answer. If the microphone is unavailable, check Windows microphone permissions or type the question and press Enter.

Wait for **Mic on** before speaking. Keep the question under 45 seconds. Silence and takes that reach the time limit are discarded. Studio restores the previous meeting audio state and displays the answer in Q&A. Use **F6** to return to your place in the reader.

Studio does not control your meeting app’s microphone. Other participants can hear you if that app is unmuted.

## Updating and recovering audio

**Already on 4.1?** Close Studio and run the latest installer once. You can keep your settings, files and saved API key. From version 4.2, click **Check for updates** at the top of the main window. Confirm **Install and restart**. Studio checks the release metadata signature and the installer’s SHA-256 before installation.

**Google Meet** · Choose the browser running the call, for example Chrome. A different app such as Telegram only hears calls inside that app. With **All system audio**, Studio can follow an active playback device if the original stream is silent. This mode can include unrelated audio. In other modes, Studio suggests an active output and lets you confirm the change.

**No audio?** Play sound in the meeting app, click **Test audio** and watch the meter. Choose **Compatibility** for the default Windows output or select the headphones or speakers used by the call. In a live session, click **Audio** or **Choose audio** to change the source without losing earlier answers. If a specific app closes, select the reopened app.

Compatibility and named outputs include all applications playing through that output. Mute unrelated sources first. Meeting audio capture and **Test audio** do not turn on the microphone. Some Windows versions offer only output capture for meeting audio.

**Short answers** · Studio usually answers in one or two sentences. Follow-ups focus on the new point. New installations default to two sentences. To change the limit, expand **Models, answer length and reading speed → Answer length**. Upgrading keeps your saved limit.

## Windows · x64

1. Run **MeetingCueStudio-Setup.exe**. It installs for your Windows account, adds Desktop and Start menu shortcuts and includes the .NET desktop runtime. This build has no Authenticode signature. Windows may display an unknown publisher warning. Check the source and SHA-256 in the release before running it.
2. Select **English** or **Русский** at the top right. For live answers, add your own [OpenAI project key](https://platform.openai.com/api-keys) once. A funded API account is required. Model access and usage charges depend on your project. Reader preview and the local sound check work offline.
3. Choose a reference document for live answers. You can also use a PPTX or a script for the reader. Studio supports DOCX, TXT, MD and PPTX directly. Searchable PDFs require a separate Python installation with PyMuPDF. In a script file, put slide markers such as `— 01 —` on separate lines.
4. Choose a playback source and set question and answer languages. Get permission before listening. Audio from other tabs of the chosen app can be included. Share only your presentation window. Windows capture exclusion is not guaranteed on all conferencing software.
5. Start listening. Automatic mode waits for a completed question. **F2** requests or reveals an answer, **F6** switches views and **F7** pauses or resumes the reader. Hold **F8** to repeat a question. Exit the session to release these shortcuts. Check important details against the original document.

Your key is stored locally in Windows Credential Manager. A saved Studio key is reused automatically. During a live session, selected meeting audio, questions, short conversation context and relevant excerpts are sent directly to OpenAI. Audio from a question you repeat with the microphone is also sent to OpenAI. The installer contains no shared account, personal files or API credits.

## Русский

[**Скачать установщик для Windows**](https://github.com/digsarab112/MeetingCueStudio/releases/latest/download/MeetingCueStudio-Setup.exe)

**Новое в 4.3.1** · При работе с элементами управления и перетаскивании окна Studio указатель остаётся обычной стрелкой. Настройки мыши в Windows не меняются.

**Ручная прокрутка** · Когда вы открываете суфлёр или возвращаетесь к нему, текст остаётся на месте. Перетаскивайте текст, используйте колесо мыши или тачпад. Кнопки **↑** и **↓** сдвигают текст на одну строку. Для автоматической прокрутки нажмите **Авто** или **F7**. Прокрутка вручную отключает автоматическую.

Нажмите **Написать речь**, чтобы открыть пустую страницу. Введите или вставьте свой текст. Пишите подряд или разделите речь на части кнопкой **+ Слайд**. Нажмите **Сохранить для суфлёра** или **Ctrl + S**, чтобы сохранить копию на компьютере. Для правки откройте **Изменить текст**. Для репетиции нажмите **Проверить суфлёр**. Интернет, ключ API и микрофон не нужны. Исходная презентация останется без изменений.

В разделе **Повторить вопрос голосом** выберите удобную клавишу до начала сеанса. По умолчанию это **F8**. Можно выбрать **Только кнопка**. Во время сеанса удерживайте клавишу или кнопку микрофона, произнесите вопрос и отпустите. Программа использует микрофон Windows только при удержании клавиши или кнопки. Как только вы её отпустите, запись остановится и вопрос отправится в OpenAI для распознавания и подготовки ответа. Если микрофон недоступен, проверьте разрешения Windows или введите вопрос вручную и нажмите Enter.

Дождитесь надписи **Микрофон вкл.** и произнесите вопрос за время до 45 секунд. Программа не отправляет тишину и записи, достигшие лимита. После отпускания кнопки она вернётся к прежнему режиму прослушивания. Ответ появится в окне вопросов. Нажмите **F6**, чтобы вернуться к тому же месту в тексте.

Программа не управляет микрофоном в приложении для звонков. Если он там включён, участники встречи могут вас слышать.

**Обновление с 4.1.** Закройте программу и один раз запустите новый установщик. Настройки, документы и сохранённый ключ API останутся на месте. Начиная с версии 4.2 нажмите **Проверить обновления** в главном окне, затем **Обновить и перезапустить**. Программа проверит подпись сведений о выпуске и контрольную сумму установщика.

**Google Meet** · Выберите браузер со звонком, например Chrome. Если выбран Telegram, слышно только это приложение. В режиме **Весь звук ПК** программа может автоматически переключиться на активный выход при отсутствии сигнала. В этом режиме могут быть слышны посторонние звуки. В остальных режимах программа предложит выход и дождётся вашего подтверждения.

**Нет звука?** Включите звук встречи, нажмите **Тест звука** и проверьте индикатор. Выберите **Совместимость** для основного выхода Windows или укажите нужные наушники либо динамики. Во время встречи нажмите **Звук** или **Выбрать звук** и смените источник. История ответов сохранится.

В режиме совместимости и при выборе конкретного выхода слышны все приложения на этом выходе. Заранее отключите посторонние звуки. При прослушивании встречи и проверке звука микрофон автоматически не включается.

**Короткие ответы** · Обычно достаточно одного или двух предложений простыми словами. При уточнении программа отвечает по существу, без повтора предыдущего ответа. При первой установке выбрано до двух предложений. Изменить предел можно в разделе **Модели, длина ответа и скорость чтения → Длина ответа**. При обновлении ваш выбор сохранится.

1. Запустите **MeetingCueStudio-Setup.exe**. Среда .NET включена. Программа добавит ярлыки на рабочий стол и в меню «Пуск». Установщик без подписи Authenticode, поэтому Windows может показать предупреждение. Перед запуском проверьте источник и контрольную сумму SHA-256 на странице выпуска.
2. Для ответов добавьте свой [ключ OpenAI API](https://platform.openai.com/api-keys) один раз. Расходы оплачиваются с баланса вашего проекта. Ключ сохраняется в диспетчере учётных данных Windows. Для просмотра текста и проверки звука ключ не нужен.
3. Выберите работу или справочный документ и, при необходимости, презентацию либо текст выступления. Поддерживаются DOCX, TXT, MD и PPTX. Для текстовых PDF нужны Python и PyMuPDF. В файле с текстом выступления укажите номер каждого слайда на отдельной строке, например `— 01 —`.
4. Выберите приложение со звуком, язык вопросов и язык ответов. Получите согласие участников. При прослушивании программа отправляет звук, вопросы, часть предыдущего диалога и фрагменты документа напрямую в OpenAI. Вопросы, которые вы повторяете через микрофон, также отправляются в OpenAI. Могут быть слышны другие вкладки того же браузера. Показывайте только окно презентации.
5. Ответы появляются автоматически. **F2** запрашивает или показывает ответ, **F6** переключает текст и вопросы, **F7** останавливает и возобновляет прокрутку. Чтобы повторить вопрос своим голосом, удерживайте **F8**. Проверяйте важные факты по оригиналу.
