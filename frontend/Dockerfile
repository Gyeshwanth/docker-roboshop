FROM nginx:alpine
RUN rm -rf /usr/share/nginx/html/* \
    /etc/nginx/conf.d/default.conf \
    /etc/nginx/nginx.conf
COPY nginx.conf /etc/nginx/nginx.conf
COPY static/ /usr/share/nginx/html/
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]





#FROM nginx
#RUN rm -rf /usr/share/nginx/html/*
#RUN rm -rf /etc/nginx/conf.d/default.conf
#RUN rm -rf /etc/nginx/nginx.conf
#ADD nginx.conf /etc/nginx/nginx.conf
#ADD static /usr/share/nginx/html/
#CMD ["nginx", "-g", "daemon off;"]
#
