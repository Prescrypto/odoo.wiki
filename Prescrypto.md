> Running our Odoo fork with a sandboxed PostgresSQL

## Development

There is currently no Vagrantfile or setup script for the main Odoo fork. As such, follow the [source installation](#source).

## Deployment

Odooku fetches an Odoo repo as configured in `odooku.json`. Add-ons can also be defined within the Odooku fork.


## Install<a name="source"></a>

- Clone repo

  ```sh
  git clone https://github.com/Prescrypto/odoo.git && cd odoo
  ```

- Download PostgreSQL 9.4

  ```sh
  docker pull postgres:9.4
  ```

- (Optional) Download pgAdmin

  ```sh
  docker pull thajeztah/pgadmin4
  ```

- Create shared network context

  ```sh
  docker network create pg
  ```

- Run PostgreSQL

  ```sh
  # postgres
  docker run -d \
    -e POSTGRES_USER=odoo \
    -e POSTGRES_PASSWORD=odoo \
    -e POSTGRES_DB=postgres \
    --name odoo_psql --net pg \
    postgres
  ```

- (Optional)  Run pgAdmin

   ```sh
   docker run -d -p 5050:5050 --name pgadmin --net pg thajeztah/pgadmin4
   ```

- (Optional) Open `http://<pgadmin ip>:5050/` and test the DB connection. The IP addresses of the Docker services can be found with:

  ```sh
  # pgAdmin would be at http://172.18.0.3:5050/
  $ docker inspect pgadmin | grep '"IPAddress"' 
              "IPAddress": "",
                      "IPAddress": "172.18.0.3",

  # PostgreSQL would be on 172.18.0.2:5432 with `odoo` as username & password
  $ docker inspect odoo_psql | grep '"IPAddress"' 
              "IPAddress": "",
                      "IPAddress": "172.18.0.2",
  ```

- Install Python 2.7 and dependencies

  ```sh
  # python
  # consult an installation guide your platform

  # go to project root
  cd ~/Projects/odoo

  # create virtualenv
  virtualenv -p /usr/bin/python2.7 prescrypto

  # activate virtualenv
  source prescrypto/bin/activate

  # install requirements
  pip install -r requirements.txt

  # when you're done, run `deactivate` to disable the virtualenv
  ```

- Install NodeJS and dependencies

  ```sh
  # node
  # consult an installation guide for your platform

  # less
  npm install -g less
  ```

- Run Odoo

  ```sh
  # -r is for PostgreSQL user, -w for password
  ./odoo-bin -r odoo -w odoo --db_host <postgres ip>
  ```

- Open http://localhost:8069/ in a browser.

## Resources

- https://www.odoo.com/documentation/10.0/setup/install.html
- https://store.docker.com/images/odoo
- https://adaptivdesign.github.io/odooku/getting-started/
- http://docs.python-guide.org/en/latest/dev/virtualenvs/
- https://www.odoo.com/documentation/10.0/reference/cmdline.html#reference-cmdline-server-database
