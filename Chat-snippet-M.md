`<script type="text/javascript">
      function parseLocale() {
        var urlParts = window.location.pathname.split('/')
        var locales = ['en', 'de']

        if (urlParts.length && urlParts[1]) {
          var locale = urlParts[1]

          if (locales.indexOf(locale) !== -1) {
            return locale
          }
        }

        return 'de'
      }

      function showTeaser(locale) {
        var chatInstance = Dialogshift.instance()

        if (locale === 'en') {
          chatInstance.setTeaserText('Hello, can we<br>help you?')
        } else {
          chatInstance.setTeaserText(
            'Hallo, können wir<br/>Ihnen weiterhelfen?'
          )
        }

        chatInstance.showTeaser()
      }

      function sendAnalytics(googleAnalyticId, cliendId) {
        if (gtag) {
          gtag('set', 'dimension1', cliendId)

          gtag('config', 'UA-126098067-1', {
            page_path: '/loadbutton',
            anonymize_ip: true,
          })

          if (googleAnalyticId) {
            gtag('config', googleAnalyticId, {
              page_path: '/loadbutton',
              anonymize_ip: true,
            })
          }
        }
      }

      var locale = parseLocale()
      var cliendId = '178'
      var client = new Dialogshift.instance({
        id: cliendId,
        locale: locale,
      })

      client.on('init', function() {
        var googleAnalyticId = client.getConfig().ga

        sendAnalytics(googleAnalyticId, cliendId)

        setTimeout(() => {
          showTeaser(locale)
        }, 4000)
      })
    </script>`