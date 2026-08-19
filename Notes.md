- PWA : Progressive Web App
    - Depends on your project.
    - Not in Play / App store, but can be installed on devices.
    - Native, Flutter, Swift are examples of native apps.

- PWA WORKING:
    - manifest.json
        - registering the app (autoupdate, prmpt)
        - Designs & Name, ShortName
    - service-worker.js
        - Middleware between the app and browser.
        - app - cache - SW - browser - internet - browser - SW - PWA
    - caching api's or data
        - LocalStorage


- Plugins:
    - npm i vite-plugin-pwa
    - vite.config.js
        - import { VitePWA } from 'vite-plugin-pwa'
        - plugins: 
        [react(), VitePWA ({ 
            registerType: 'autoUpdate',
            manifest: {
                name: 'My App',
                short_name: 'App',
                description: 'My Awesome App',
                theme_color: '#1a1a1a',
                background_color: '#ffffff',
                display: 'standalone',
            } 
            })
        ]
    - main.jsx
        - import { registerSW } from 'virtual:pwa-register'
        - registerSW({ immediate: true })
        