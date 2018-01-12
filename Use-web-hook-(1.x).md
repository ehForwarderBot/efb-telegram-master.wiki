> This documentation is applicable for EH Forwarder Bot 1.5.0 (1.4.4-dev.11) onwards.  
> Updated on 11 February 2017.

To cater the wide variety of usages and applications of webhooks, EFB Telegram Master (ETM) can be extended with you custom method of retrieving messages from Telegram. To do so, you should extend another class from EFB, with a separate channel import path to avoid conflicts, then override the method `polling_from_tg(self)` with your own methods. You can get access to the updater (`telegram.Updater` instance) from `self.bot`. Do not forget to register your extended class to `config.py`.

Note that this method **must not** be blocking, otherwise messages from slave channels will not be processed.

## Example
A very simple example that directly listens to the 443 port for requests from Telegram, with a publicly recognised SSL certificate.

Firstly you should be ready with:
* Your public IP address or domain name (e.g.: `8.8.8.8`)
* A widely recognised private key and public certificate with CN pointed to your IP/domain. (e.g.: `/var/cert/private.key` and `/var/cert/cert.pem`)
* Something that only you know, bot token is a good choice.

Then the extended channel, `plugins/etm_webhook.py`
```python
from plugins.eh_telegram_master import TelegramChannel
import config

class ETM_Webhook(TelegramChannel):
    def polling_from_tg(self):
        token = getattr(config, self.channel_id)['token']
        self.bot.start_webhook(listen='0.0.0.0',
                               port=443,
                               url_path=token,
                               key='/var/cert/private.key',
                               cert='/var/cert/cert.pem',
                               webhook_url='https://8.8.8.8:443/%s' % token)
```

> Adopted from [RoyXiang/ehForwarderBot/d774bb5](https://github.com/RoyXiang/ehForwarderBot/commit/d774bb5).

Then update your `config.py`:
```python
master_channel = ("plugins.etm_webhook", "ETM_Webhook")
# ...
```

For other advanced usages, such as reverse proxy with web servers, integration with WSGI, or other ways to programmatically process messages, please refer to the [`python-telegram-bot` Webhook Guide](https://github.com/python-telegram-bot/python-telegram-bot/wiki/Webhooks). If you want to learn how to set up webhook, please visit [Telegram's official guide to webhooks](https://core.telegram.org/bots/webhooks).