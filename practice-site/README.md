# VoltPath EV Charging Demo

A locally hosted portfolio prototype for an EV charging station. It demonstrates connector availability, a charging-session estimate, energy and cost totals, and a mock payment flow.

## Run locally over HTTPS

The app is served over HTTPS with a local development certificate. The certificate files and private CA key live outside this repository.

### Create local certificates (one time)

In Ubuntu/WSL, run these commands. The server certificate is valid for this computer's current Wi-Fi IP, `192.168.1.24`, and `localhost`.

```bash
mkdir -p ~/.config/voltpath/ca ~/.config/voltpath/server
chmod 700 ~/.config/voltpath/ca ~/.config/voltpath/server
umask 077

openssl genrsa -out ~/.config/voltpath/ca/rootCA.key 4096
openssl req -x509 -new -key ~/.config/voltpath/ca/rootCA.key \
  -sha256 -days 3650 \
  -out ~/.config/voltpath/ca/rootCA.crt \
  -subj "/CN=VoltPath Local Development CA" \
  -addext "basicConstraints=critical,CA:TRUE" \
  -addext "keyUsage=critical,keyCertSign,cRLSign"

openssl genrsa -out ~/.config/voltpath/server/server.key 2048
openssl req -new -key ~/.config/voltpath/server/server.key \
  -out ~/.config/voltpath/ca/server.csr \
  -subj "/CN=192.168.1.24"
cat > ~/.config/voltpath/ca/server.ext <<'EOF'
subjectAltName=IP:192.168.1.24,DNS:localhost
basicConstraints=critical,CA:FALSE
keyUsage=critical,digitalSignature,keyEncipherment
extendedKeyUsage=serverAuth
EOF
openssl x509 -req \
  -in ~/.config/voltpath/ca/server.csr \
  -CA ~/.config/voltpath/ca/rootCA.crt \
  -CAkey ~/.config/voltpath/ca/rootCA.key \
  -CAcreateserial \
  -out ~/.config/voltpath/server/server.crt \
  -days 365 -sha256 \
  -extfile ~/.config/voltpath/ca/server.ext
chmod 600 ~/.config/voltpath/ca/rootCA.key ~/.config/voltpath/server/server.key
chmod 644 ~/.config/voltpath/ca/rootCA.crt ~/.config/voltpath/server/server.crt
```

`rootCA.key` is the CA's private signing key. Never copy it to your phone, put it in the app, or commit it to Git. The container receives rootCA.crt, server.crt, and server.key through read-only mounts; rootCA.key is never mounted.

### Build and start the HTTPS container

From `practice-site` in Ubuntu/WSL:

```bash
docker build -t voltpath-demo .
docker stop voltpath-demo
docker rm voltpath-demo
docker run --name voltpath-demo -d \
  -p 192.168.1.24:8443:443 \
  -v "$HOME/.config/voltpath/server:/etc/nginx/certs:ro" \
  -v "$HOME/.config/voltpath/ca/rootCA.crt:/tmp/voltpath-rootCA.crt:ro" \
  voltpath-demo
```

Open [https://192.168.1.24:8443](https://192.168.1.24:8443) on the computer or a phone on the same Wi-Fi. The container is bound only to the computer's Wi-Fi IP and publishes only HTTPS. The unrelated `practice-site` container on port 8080 is unchanged.

Verify the certificate and HTTPS response from Ubuntu/WSL:

```bash
curl --cacert ~/.config/voltpath/ca/rootCA.crt https://192.168.1.24:8443/
docker ps --filter name=voltpath-demo
docker inspect --format '{{json .State.Health}}' voltpath-demo
docker logs --tail 20 voltpath-demo
```

If your Wi-Fi IP changes, update the IP in `nginx/default.conf` and the certificate's `server.ext`, then reissue the server certificate using the existing CA. Do not generate a new CA unless you also plan to reinstall its certificate on the phone.

### Trust the local CA on your Realme phone

Android must trust `rootCA.crt` before Chrome will show a trusted HTTPS connection. Copy **only** `rootCA.crt` to the phone (for example, over USB). The WSL file is at `\\wsl.localhost\Ubuntu\home\saiyalla\.config\voltpath\ca\rootCA.crt`.

On Realme UI, look in **Settings → Security & privacy** (or **Password & security**) → **More security settings / System security** → **Encryption & credentials** → **Install a certificate** → **CA certificate**. Select `rootCA.crt` and confirm the Android prompts. Menu names vary by Android/Realme UI version. Then close and reopen Chrome and visit `https://192.168.1.24:8443`.

Android may warn that a user-installed CA can monitor secure traffic. That warning is expected for a local development CA. Install only the CA you created, and remove it from **Trusted credentials → User** when you no longer need this demo. You can check the CA certificate's identity with:

```bash
openssl x509 -in ~/.config/voltpath/ca/rootCA.crt -noout -subject -fingerprint -sha256
```

If Android still reports a certificate error, do not bypass it. Check that the phone is on the same Wi-Fi, that you installed `rootCA.crt` as a CA certificate, and that the certificate IP matches the computer's current Wi-Fi IP.

### Security notes

- The local CA encrypts and authenticates this demo only on devices where its root certificate has been deliberately installed. It is not a publicly trusted certificate.
- The CA private key stays in `~/.config/voltpath/ca/rootCA.key`; never share or commit it. The container receives only the server certificate and its private key through a read-only mount.
- Do not enter real passwords or payment details. The app has mock checkout only and no production authentication or backend.
- This local HTTPS setup does not make the app available over the public internet. Keep the CA trusted only while you need it, and remove it from Android's user-installed CA list when finished.

## App structure

```text
practice-site/
├── index.html
├── Dockerfile
├── css/
│   └── styles.css
├── nginx/
│   └── default.conf
└── js/
    ├── app.js
    ├── data/
    │   └── station.js
    ├── services/
    │   ├── charging.js
    │   └── storage.js
    └── utils/
        └── format.js
```

- `index.html` contains the accessible page structure and dialog.
- `css/styles.css` contains the responsive visual design.
- `js/data/station.js` holds the sample station, connector ratings, demo tariff, and initial session.
- `js/services/charging.js` calculates estimated energy, state of charge, duration, and cost.
- `js/services/storage.js` saves demo sessions in this browser's local storage.
- `js/utils/format.js` formats currency, energy, and time for display.
- `js/app.js` renders the dashboard and handles the demo session and payment interactions.

## Demo behavior and limitations

- The sample station has four connectors, a sample tariff of **₹18/kWh**, and one seeded charging session so the dashboard is populated on first visit. Change these examples in `js/data/station.js`.
- The demo clock advances one simulated minute per real second. It is accelerated so a charging session can be shown during a portfolio demonstration.
- Session estimates use the connector's rated power. Real EV charging can slow as the battery fills, and a production ETA should use live charger and vehicle data.
- Data is stored only in the current browser profile. It is not shared between visitors or devices and there is no backend or cloud deployment.
- The checkout is simulated. It does not collect card details or transfer money.
- This prototype is not connected to physical charging equipment. A production system would need an EV charger/backend integration, persistent server-side data, authentication, and a payment-provider integration.

## Learning milestones

1. Build the station and connector layout with HTML and responsive CSS.
2. Organize browser logic into ES modules for sample data, charging calculations, storage, formatting, and UI behavior.
3. Use a short accelerated session to see status, estimated time, kWh, and cost update.
4. Finish a session, complete mock checkout, and observe the port become available again.
5. Build and run the static site as an Nginx container with Docker.
