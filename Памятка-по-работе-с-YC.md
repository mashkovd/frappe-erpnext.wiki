# Получение дисков
yc compute disk list

# Создание снимка
yc compute snapshot create
     --name **snapshot_28.09.2019**
     --description "snapshot for upgrade frappe"
     --disk-id _ef3ijodfml0e2qfq8bd1_

# Получение снимков
yc compute snapshot list

# Создание vm из снимка
 yc compute instance create     
     --name  frappe-upgrade 
     --zone ru-central1-a     
     --public-ip     
     --create-boot-disk snapshot-name=**snapshot-28092019**    
     --ssh-key "C:\Users\Mashk\id_rsa.pub"

Получение OAuth-токен
https://oauth.yandex.ru/authorize?response_type=token&client_id=1a6990aa636648e9b2ef855fa7bec2fb

Получение IAM-токен
curl -d "{\"yandexPassportOauthToken\":\"oauth-token\"}" "https://iam.api.cloud.yandex.net/iam/v1/tokens"
