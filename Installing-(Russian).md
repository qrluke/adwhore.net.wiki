## установка
**ADWHORE.NET** - это программа, которая устанавливается как **[[расширение браузера|Glossary-(Russian)#что-такое-расширение-браузера]]**.  

Расширение **ADWHORE.NET** размещено в **[Chrome Web Store](https://chrome.google.com/webstore/detail/adwhorenet/emfkjghgdkajicmnicojahgojkemagcm)** и **[Firefox Add-ons](https://addons.mozilla.org/ru/firefox/addon/adwhore-net/)**.  
Расширение будет автообновляться после того, как модераторы магазина проверят изменения.

Не смотря на то, что для всех поддерживаемых браузеров используется один и тот же код, метод установки может отличаться.

## Yandex.Browser
Яндекс Браузер использует порезанный каталог расширений Opera add-ons, но он очень неудобен для разработчиков из-за очень больших сроков проверки обновлений (30+ дней). 
 
* **Пользователям Яндекс.Браузера нужно устанавливать расширение через [Chrome Web Store](https://chrome.google.com/webstore/detail/adwhorenet-for-youtube/emfkjghgdkajicmnicojahgojkemagcm)**
  * ![Нажмите кнопку "Установить", чтобы установить](https://i.imgur.com/SuWKVjj.png)

## Firefox
Firefox не основан на Chromium и использует свой собственный магазин расширений.  

Расширение полностью совместимо с Firefox.

* **Устанавливать нужно [отсюда](https://addons.mozilla.org/ru/firefox/addon/adwhore-net/)**
  * ![Нажмите "Добавить в Firefox", чтобы установить расширение.](https://i.imgur.com/OJGBxwL.png)
## Google Chrome, Chromium
* **Большинство Chromium-подобных браузеров поддерживают установку через [Chrome Web Store](https://chrome.google.com/webstore/detail/adwhorenet-for-youtube/emfkjghgdkajicmnicojahgojkemagcm)**
  * ![Нажмите кнопку "Установить", чтобы установить](https://i.imgur.com/SuWKVjj.png)

## Opera
Opera основан на Chromium, но продвигает свой собственный магазин расширений - Opera Add-ons.  

К сожалению, им невозможно пользоваться, из-за того, что каждое обновление проверяется модераторами месяцами.  

Расширение нужно установить через **[Chrome Web Store](https://chrome.google.com/webstore/detail/adwhorenet-for-youtube/emfkjghgdkajicmnicojahgojkemagcm)**, но это не так просто, потому что **Opera не поддерживает установку из CWS напрямую**.  


* **Когда вы откроете CWS, вы не увидите кнопку установки, но сверху должна появится кнопка:**  
  * ![Нажмите "Установить расширение" наверху](https://i.imgur.com/saxTsE2.png)
* **Нажмите кнопку "Установить расширение", после чего у вас появится кнопка для установки:**  
  * ![Теперь появилась кнопка и вы пожете установить расширение](https://i.imgur.com/yK8Hc87.png)
* **Должна открыться страница менеджера расширений, где вам нужно подтвердить установку расширения:**  
  * ![Нажмите кнопку "Установить"](https://i.imgur.com/VUPnDkR.png)  

P.S. Если у вас возникли проблемы, попробуйте установить **[[это расширение|https://addons.opera.com/ru/extensions/details/install-chrome-extensions/]]**, а потом **[ADWHORE.NET](https://chrome.google.com/webstore/detail/adwhorenet-for-youtube/emfkjghgdkajicmnicojahgojkemagcm)**.

## Edge Chromium
Старый браузер Microsoft Edge не поддерживает расширение.  
15 января 2020 года вышел браузер Edge Chromium, совместимый с ADN.  

* **Расширения в Edge Chromium можно установить через  [Chrome Web Store](https://chrome.google.com/webstore/detail/adwhorenet-for-youtube/emfkjghgdkajicmnicojahgojkemagcm)**
  * ![Нажмите "Добавить в Chrome"](https://i.imgur.com/TlAvdgF.png)

## установка распакованного расширения
Если вы не хотите пользоваться Chrome Web Store или Firefox Add-ons, вы можете установить расширение вручную.  

Для этого перейдите на страницу **[релизов](https://github.com/qrlk/adwhore.net/releases)**, скачайте архив с релизом и распакуйте его.  
Папка 'src' содержит исходный код расширения, который можно установить в браузер.

* **Chromium**
  * Откройте URL `chrome://extensions` в браузере на основе Chromium.
  * Включите "Режим разработчика" в правом верхнем углу страницы. 
  * Нажмите кнопку "Загрузить распакованное расширение" в левом верхнем углу страницы. 
  * Укажите путь к папке 'src'.
* **Firefox**
  * Откройте URL `about:debugging#/runtime/this-firefox` в Firefox.
  * Нажмите кнопку "Загрузить временное дополнение" в левом верхнем углу страницы. 
  * Укажите путь к файлу 'manifest.json' в папке 'src'.

**P.S. При ручной установке вы теряете возможность автообновления.**
