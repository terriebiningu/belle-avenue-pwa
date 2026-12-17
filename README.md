# Belle Avenue

Belle Avenue is an installable household service-payment receipt app. Set one payer, add people who receive payments, record the amount and service, and capture the receiver's signature on the device. Each saved receipt has a date-coded reference number. Monthly and yearly reports summarize paid amounts by currency and receiver.

## WhatsApp confirmations

After saving a receipt, choose **Send on WhatsApp** to open WhatsApp with a confirmation message addressed to the receiver. Review and send it in WhatsApp. The message contains the receipt number, amount, service, payer, receiver, and date. It does not attach the signature image.

## Privacy and storage

Payer details, people, payments, and signature images are stored in this browser's local IndexedDB; no account, remote database, analytics, or cloud sync is used. Records do not move between devices. Download a JSON backup and keep it somewhere private; it contains names, phone numbers, amounts, and signatures. Restore validates the backup and replaces the current records only after confirmation.

## Run and install

Serve this folder through `localhost` or an HTTPS static host. Service workers do not work from `file://`. There are no build steps or remote runtime dependencies. The service worker caches the app shell for offline use after the first visit. WhatsApp confirmations require an internet connection and WhatsApp.

- **Android:** Open the hosted URL in Chrome, open the browser menu, then choose **Install app** or **Add to Home screen**.
- **iPhone/iPad:** Open the hosted URL in Safari, tap **Share**, choose **Add to Home Screen**, then **Add**.
- **Desktop:** Use **Install app** or the browser's install option when available.

