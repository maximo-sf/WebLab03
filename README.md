# Weblab 3: HTTPS in Apache with a self-signed certificate

* `dns` (`ns1.olimpo.test` — `192.168.57.10`): DNS server.
* `web` (`mercurio.olimpo.test` — `192.168.57.11`): web server hosting `apolo.olimpo.test` and `atenea.olimpo.test`.

Both sites now serve traffic over HTTPS using a self-signed certificate and redirect HTTP requests to HTTPS.

## Getting Started and Testing

```bash
vagrant up
hurl --test tests/test-weblab3.hurl
```

Commands to spin up the environment with Vagrant and run the Hurl test suite from the host machine.

```bash
winget install Orange-OpenSource.Hurl
```

If you are on Windows and do not have Hurl installed yet, run this command (requires opening a new terminal afterward).

### Project Structure

* `Vagrantfile`: definition of the `dns` and `web` machines.
* `apache2-provision.sh`: automated provisioning for the firewall, certificate, and Apache.
* `dns-provision.sh`: DNS server configuration.
* `files/mercurio.olimpo.test/`: `olimpo.cnf` and Apache `.ssl.conf` / `.conf` files.
* `files/apolo.olimpo.test/` and `files/atenea.olimpo.test/`: web content for each site.
* `tests/test-weblab3.hurl` and `tests/test-weblab2.hurl`: validation tests (weblab-2 tests now return `302` due to the HTTPS redirect).
* `img/`: screenshots.

Steps 1 through 5 are executed inside the web machine via `vagrant ssh web`.

## 1. Firewall with UFW

```bash
sudo apt install ufw
sudo ufw allow ssh
sudo ufw allow http
sudo ufw allow https
sudo ufw enable
sudo ufw status
```

On Debian, the `Apache Full` profile is not available, so `ufw` is installed and ports for SSH, HTTP, and HTTPS are explicitly allowed.

![ufw status](img/ufw-status.png)

## 2. Self-Signed Certificate with SAN

```ini
[ req ]
default_bits       = 2048
default_keyfile    = /etc/ssl/private/olimpo.test.key
distinguished_name = req_distinguished_name
x509_extensions    = v3_req
prompt             = no

[ req_distinguished_name ]
countryName            = ES
stateOrProvinceName    = Andalucía
localityName           = Granada
organizationName       = Olimpo SA
organizationalUnitName = OlimpoDev
commonName             = *.olimpo.test
emailAddress           = webmaster@olimpo.test

[ v3_req ]
basicConstraints = CA:FALSE
keyUsage         = nonRepudiation, digitalSignature, keyEncipherment
subjectAltName   = @alt_names

[ alt_names ]
DNS.1 = *.olimpo.test
DNS.2 = olimpo.test
```

Contents of `files/mercurio.olimpo.test/olimpo.cnf`, used to non-interactively generate the private key and X.509 certificate including the `subjectAltName` field (`*.olimpo.test` and `olimpo.test`) required by modern browsers.

![The file olimpo.cnf](img/olimpo-cnf.png)

```bash
cd /vagrant/files/mercurio.olimpo.test
sudo openssl req -x509 -nodes -days 825 -newkey rsa:2048 \
    -keyout /etc/ssl/private/olimpo.test.key \
    -out /etc/ssl/certs/olimpo.test.crt \
    -config olimpo.cnf
```

Generates the private key and self-signed certificate using the `olimpo.cnf` template.

![Creating the key and the certificate](img/openssl-config.png)

```bash
openssl x509 -in /etc/ssl/certs/olimpo.test.crt -noout -text | grep -A 2 "Subject Alternative Name"
```

Verifies that the Subject Alternative Names (SAN) were properly embedded in the certificate.

![SAN of the certificate](img/san-verificacion.png)

## 3. Key and Certificate Ownership and Permissions

```bash
sudo chown root:ssl-cert /etc/ssl/private/olimpo.test.key
sudo chmod 640 /etc/ssl/private/olimpo.test.key
sudo chown root:root /etc/ssl/certs/olimpo.test.crt
sudo chmod 644 /etc/ssl/certs/olimpo.test.crt
```

Sets restrictive ownership, group (`ssl-cert` for the private key), and read permissions on both SSL files.

![Owner and permissions](img/permisos-clave-certificado.png)

## 4. SSL and Redirect for `apolo.olimpo.test`

```apache
<IfModule mod_ssl.c>
  <VirtualHost _default_:443>
    ServerAdmin webmaster@olimpo.test
    ServerName apolo.olimpo.test
    DocumentRoot /var/www/apolo.olimpo.test
    ErrorLog ${APACHE_LOG_DIR}/apolo.olimpo.test.error.log
    CustomLog ${APACHE_LOG_DIR}/apolo.olimpo.test.access.log combined
    SSLEngine on
    SSLCertificateFile /etc/ssl/certs/olimpo.test.crt
    SSLCertificateKeyFile /etc/ssl/private/olimpo.test.key
    <Directory /var/www/apolo.olimpo.test>
      SSLRequireSSL
    </Directory>
  </VirtualHost>
</IfModule>
```

Port `443` `VirtualHost` definition in `files/mercurio.olimpo.test/apolo.olimpo.test.ssl.conf`, enabling `SSLEngine` and `SSLRequireSSL`.

![apolo.olimpo.test.ssl.conf](img/apolo-ssl-conf.png)

```bash
sudo cp /vagrant/files/mercurio.olimpo.test/apolo.olimpo.test.ssl.conf /etc/apache2/sites-available/
sudo a2enmod ssl
sudo a2ensite apolo.olimpo.test.ssl.conf
sudo apache2ctl configtest
sudo systemctl reload apache2
```

Copies the configuration, enables the `ssl` module and virtual host, tests syntax, and reloads Apache.

![Configtest and reload](img/apolo-configtest-reload.png)

Since the certificate is self-signed, the browser displays an initial security warning; once bypassed, the encrypted site loads:

![apolo by HTTPS](img/https-apolo-pagina.png)

```bash
sudo cp /vagrant/files/mercurio.olimpo.test/apolo.olimpo.test.conf /etc/apache2/sites-available/
sudo apache2ctl configtest
sudo systemctl reload apache2
grep Redirect /etc/apache2/sites-available/apolo.olimpo.test.conf
```

Applies `apolo.olimpo.test.conf` containing `Redirect / https://apolo.olimpo.test/` under `ServerName` on port `80` and reloads Apache.

![Redirect in the configuration](img/apolo-redirect-conf.png)

Requesting `http://apolo.olimpo.test` in the browser automatically redirects to `https://apolo.olimpo.test`:

![Redirected to https](img/redireccion-apolo.png)

## 5. SSL and Redirect for `atenea.olimpo.test`

```apache
<IfModule mod_ssl.c>
  <VirtualHost _default_:443>
    ServerAdmin webmaster@olimpo.test
    ServerName atenea.olimpo.test
    DocumentRoot /var/www/atenea.olimpo.test
    ErrorLog ${APACHE_LOG_DIR}/atenea.olimpo.test.error.log
    CustomLog ${APACHE_LOG_DIR}/atenea.olimpo.test.access.log combined
    SSLEngine on
    SSLCertificateFile /etc/ssl/certs/olimpo.test.crt
    SSLCertificateKeyFile /etc/ssl/private/olimpo.test.key
    <Directory /var/www/atenea.olimpo.test>
      SSLRequireSSL
    </Directory>
  </VirtualHost>
</IfModule>
```

Equivalent SSL configuration for `atenea.olimpo.test` in `files/mercurio.olimpo.test/atenea.olimpo.test.ssl.conf` adapting `ServerName`, log paths, and `DocumentRoot`.

![atenea.olimpo.test.ssl.conf](img/atenea-ssl-conf.png)

```bash
sudo cp /vagrant/files/mercurio.olimpo.test/atenea.olimpo.test.ssl.conf /etc/apache2/sites-available/
sudo a2ensite atenea.olimpo.test.ssl.conf
sudo cp /vagrant/files/mercurio.olimpo.test/atenea.olimpo.test.conf /etc/apache2/sites-available/
sudo apache2ctl configtest
sudo systemctl reload apache2
grep Redirect /etc/apache2/sites-available/atenea.olimpo.test.conf
```

Enables the Atenea SSL virtual host and activates the `Redirect / https://atenea.olimpo.test/` rule on port `80`.

![Redirect of atenea](img/atenea-redirect-conf.png)

Browser verification of the automatic HTTP-to-HTTPS redirect on `atenea.olimpo.test`:

![Redirected to https](img/redireccion-atenea.png)

## 6. Automation and Hurl Tests

```bash
hurl --test tests/test-weblab3.hurl
```

The `apache2-provision.sh` script automates the entire setup as `root` during `vagrant up` (`ufw --force enable`, certificate creation using the full path to `olimpo.cnf`, permissions, copying configurations with `Redirect`, and restarting Apache). The command above validates all four scenarios from the host (`302` redirects on HTTP and `200` responses on HTTPS using `insecure: true`).

![Hurl tests](img/hurl-weblab3.png)

### Additional Notes

* `olimpo.test.key` and `olimpo.test.crt` are used consistently throughout, along with a `.gitattributes` file to preserve Linux line endings when cloning on Windows.
* If the Windows host does not query the lab DNS server, add `192.168.57.11 apolo.olimpo.test atenea.olimpo.test` to its `hosts` file.