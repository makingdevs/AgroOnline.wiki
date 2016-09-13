Esta es la configuración los environments de Nos Unimos.

Esta configuración debe ser agregada en el archivo 'config/secret.yml', donde se obtendrán las llaves para el envio de email y el subir archivos a aws

Nota: las llaves deberán ser solicitadas al administrador del proyecto

```yml
development:
  secret_key_base: makingdevs
  mailer_host: ENV['VARIABLE_HOST']
  mailer_port: ENV['VARIABLE_PORT']
  mailer_user: ENV['VARIABLE_USERNAME']
  mailer_passwrod: ENV['VARIABLE_PASSWORD']
  aws_access_key_id: ENV['AWS_ACCESS_KEY_ID']
  aws_access_key: ENV['AWS_SECRET_ACCESS_KEY']
  aws_bucket_name: ENV['AWS_BUCKET_NAME']
  aws_bucket_region: ENV['AWS_BUCKET_REGION']
  bonsai_url: ENV['BONSAI_URL']

environment:
  secret_key_base: supersecretkeybase

production:
  secret_key_base: makingdevs
  mailer_host: ENV['VARIABLE_HOST']
  mailer_port: ENV['VARIABLE_PORT']
  mailer_user: ENV['VARIABLE_USERNAME']
  mailer_passwrod: ENV['VARIABLE_PASSWORD']
  aws_access_key_id: ENV['AWS_ACCESS_KEY_ID']
  aws_access_key: ENV['AWS_SECRET_ACCESS_KEY']
  aws_bucket_name: ENV['AWS_BUCKET_NAME']
  aws_bucket_region: ENV['AWS_BUCKET_REGION']
  bonsai_url: ENV['BONSAI_URL']

```

Una vez que tengas estas variables en el archivo deberas de agregar las variables de entorno

```shell

export VARIABLE_HOST=""
export VARIABLE_PORT=
export VARIABLE_USERNAME=""
export VARIABLE_PASSWORD=""
export AWS_ACCESS_KEY_ID=""
export AWS_SECRET_ACCESS_KEY=""
export AWS_BUCKET_NAME=""
export AWS_BUCKET_REGION=""

```