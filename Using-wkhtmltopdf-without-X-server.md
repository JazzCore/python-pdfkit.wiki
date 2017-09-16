wkhtmltopdf needs a X server. If you're running your application on a VPS, you probably don't have one installed. The solution is install a "virtual" X server.

# Linux

## Debian/Ubuntu

To install `wkhtmltopdf` in a Debian/Ubuntu server, follow this steps(as root):

    apt-get install wkhtmltopdf
    apt-get install xvfb
    echo -e '#!/bin/bash\nxvfb-run -a --server-args="-screen 0, 1024x768x24" /usr/bin/wkhtmltopdf -q $*' > /usr/bin/wkhtmltopdf.sh
    chmod a+x /usr/bin/wkhtmltopdf.sh
    ln -s /usr/bin/wkhtmltopdf.sh /usr/local/bin/wkhtmltopdf
    wkhtmltopdf http://www.google.com output.pdf

_Note: Docker Ubuntu 16.04 & Ansible &mdash; Remove the `-e` argument on the `echo` command._

Reference: [Installing wkhtmltopdf on Ubuntu Server 12.04](http://fedir.github.io/web/blog/2013/09/25/install-wkhtmltopdf-on-ubuntu/)