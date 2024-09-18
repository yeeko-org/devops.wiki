PASO A PASO CUANDO SE CAE SUPERVISOR

Primero hacer un respaldo del archivo supervisord.conf

    cd /etc/supervisor/
    sudo apt-get remove supervisor

ACEPTAR

    cd ..
    sudo apt-get purge supervisor

ACEPTAR

    sudo apt autoremove
    sudo apt-get purge supervisor
    sudo rm -rf supervisor/
    sudo apt-get install supervisor
    cd supervisor/
    sudo chmod 777 -R conf.d/

INSERTAR LO QUE TENÍAMOS en supervisord.conf

    sudo supervisorctl reread
    sudo supervisorctl update
    sudo supervisorctl status
    sudo systemctl restart nginx