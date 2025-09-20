## CONSTRUIR IMAGENES

docker compose down -v
docker compose build
docker compose up -d fim

## VERIFICA LA BASE CREADA
docker compose exec fim sh -lc "nl -ba /etc/aide/aide.conf | sed -n '1,60p'"


## INICIALIZAR LA BASELINE DE AIDE
docker compose exec fim sh -lc "aide --init -c /etc/aide/aide.conf && mv /var/lib/aide/aide.db.new /var/lib/aide/aide.db && echo ' Baseline creada'"


## HACER UN CAMBIO EN LA CARPETA MONITOREADA
echo "Hola FIM" > watched/test.txt

## EJECUTAR LA VERIFICACION
docker compose exec fim sh -lc "aide --check -c /etc/aide/aide.conf | sed -n '1,200p'"

