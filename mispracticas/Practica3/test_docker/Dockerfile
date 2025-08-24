FROM rockylinux:8
LABEL maintainer="Simon Colonia"

# Instala Apache (httpd) y limpia cachés
RUN dnf -y update && dnf -y install httpd && dnf clean all

# Página simple
RUN echo "<h1>Bienvenidos por parte de Simon Colonia Amador</h1>" > /var/www/html/index.html
EXPOSE 80
CMD ["/usr/sbin/httpd","-D","FOREGROUND"]
