# Meeting Cue Studio 4.2.2

[**Download the Windows installer**](https://github.com/digsarab112/MeetingCueStudio/releases/latest/download/MeetingCueStudio-Setup.exe) · [Releases and checksums](https://github.com/digsarab112/MeetingCueStudio/releases/latest)

Meeting Cue Studio combines scrolling speaker notes with live questions and suggested answers based on a document you choose. The interface is available in Russian and English.

**Shorter answers in 4.2.2** · Studio starts with a direct answer in everyday language and usually stops after one or two sentences. Follow-ups focus on the new point. New installations default to two sentences. To change the limit, expand **Models, answer length and reading speed → Answer length**. Upgrading keeps the saved limit.

## Updating and recovering audio

**Already on 4.1?** Close Studio and run the latest installer once. You can keep your settings, files and saved API key. From version 4.2, click **Check for updates** at the top of the main window. Confirm **Install and restart**. Studio checks the release signature and the installer’s SHA-256 before installation.

**Google Meet** · Choose the browser running the call, for example Chrome. A different app such as Telegram only hears calls inside that app. With **All system audio**, Studio can follow an active playback device if the original stream is silent. This mode can include unrelated audio. In other modes, Studio suggests an active output and lets you confirm the change.

**No audio?** Play sound in the meeting app, click **Test audio** and watch the meter. Choose **Compatibility** for the default Windows output or select the headphones or speakers used by the call. In a live session, click **Audio** or **Choose audio** to change the source without losing earlier answers. If a specific app closes, select the reopened app.

Compatibility and named outputs include all applications playing through that output. Mute unrelated sources first. The microphone is never selected. Some Windows versions offer only output capture.

## Windows · x64

1. Run **MeetingCueStudio-Setup.exe**. It installs for your Windows account, adds Desktop and Start menu shortcuts and includes the .NET desktop runtime. This build is unsigned. Windows may display an unknown publisher warning. Check the source and SHA-256 in the release before running it.
2. Select **English** or **Русский** at the top right. For live answers, add your own [OpenAI project key](https://platform.openai.com/api-keys) once. A funded API account is required. Model access and usage charges depend on your project. Reader preview and the local sound check work offline.
3. Choose a reference file and optionally a PPTX or script. Use DOCX, TXT, MD or PPTX for built-in support. Searchable PDFs require a separate Python installation with PyMuPDF. A script can use separate lines such as `— 01 —` to mark slides.
4. Choose a playback source and set question and answer languages. Get permission before listening. Audio from other tabs of the chosen app can be included. Share only your presentation window. Windows capture exclusion is not guaranteed on all conferencing software.
5. Start listening. Automatic mode waits for a completed question. **F2** requests or reveals an answer, **F6** switches views and **F7** pauses or resumes the reader. Exit the session to release these shortcuts. Check important details against the original document.

Your key is stored locally in Windows Credential Manager. A saved Studio key is reused automatically. During a live session, selected playback audio, questions, short conversation context and relevant excerpts are sent directly to OpenAI. The installer contains no shared account, personal files or API credits.

## Русский

**Короткие ответы в 4.2.2** · Обычно достаточно одного или двух предложений простыми словами. При уточнении программа отвечает по существу, без повтора предыдущего ответа. При первой установке выбрано до двух предложений. Изменить предел можно в разделе **Модели, длина ответа и скорость чтения → Длина ответа**. При обновлении ваш выбор сохранится.

**Обновление с 4.1.** Закройте программу и один раз запустите новый установщик. Настройки, документы и сохранённый ключ API останутся на месте. Начиная с версии 4.2 нажмите **Проверить обновления** в главном окне, затем **Обновить и перезапустить**. Программа проверит подпись сведений о выпуске и контрольную сумму установщика.

**Google Meet** · Выберите браузер со звонком, например Chrome. Если выбран Telegram, слышно только это приложение. В режиме **Весь звук ПК** программа может автоматически переключиться на активный выход при отсутствии сигнала. В этом режиме могут быть слышны посторонние звуки. В остальных режимах программа предложит выход и дождётся вашего подтверждения.

**Нет звука?** Включите звук встречи, нажмите **Тест звука** и проверьте индикатор. Выберите **Совместимость** для основного выхода Windows или укажите нужные наушники либо динамики. Во время встречи нажмите **Звук** или **Выбрать звук** и смените источник. История ответов сохранится.

В режиме совместимости и при выборе конкретного выхода слышны все приложения на этом выходе. Заранее отключите посторонние звуки. Микрофон не используется.

[**Скачать установщик для Windows**](https://github.com/digsarab112/MeetingCueStudio/releases/latest/download/MeetingCueStudio-Setup.exe)

1. Запустите **MeetingCueStudio-Setup.exe**. Среда .NET включена. Программа добавит ярлыки на рабочий стол и в меню «Пуск». Установщик без цифровой подписи, поэтому Windows может показать предупреждение. Перед запуском проверьте источник и контрольную сумму SHA-256 на странице выпуска.
2. Для ответов добавьте свой [ключ OpenAI API](https://platform.openai.com/api-keys) один раз. Расходы оплачиваются с баланса вашего проекта. Ключ сохраняется в диспетчере учётных данных Windows. Для просмотра текста и проверки звука ключ не нужен.
3. Выберите работу или справочный документ и, при необходимости, презентацию либо текст выступления. Поддерживаются DOCX, TXT, MD и PPTX. Для текстовых PDF нужны Python и PyMuPDF. Разделяйте слайды строками вида `— 01 —`.
4. Выберите приложение со звуком, язык вопросов и язык ответов. Получите согласие участников. При прослушивании программа отправляет звук, вопросы, часть предыдущего диалога и фрагменты документа напрямую в OpenAI. Могут быть слышны другие вкладки того же браузера. Показывайте только окно презентации.
5. Ответы появляются автоматически. **F2** запрашивает или показывает ответ, **F6** переключает текст и вопросы, **F7** останавливает и возобновляет прокрутку. Проверяйте важные факты по оригиналу.
