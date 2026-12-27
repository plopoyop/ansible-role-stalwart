# Upgrading

## From Stalwart 0.16 to 1.x

Stalwart 1.x cannot open a 0.16 data store. The store has to be copied to a
new, empty store with [stalwart-migrate](https://github.com/stalwartlabs/stalwart-migrate)
(see the [upstream guide](https://stalw.art/docs/install/upgrade/from-0-16/)).
Until `stalwart_store_migrated` is set, the role refuses to switch an existing
installation between 0.x and 1.x.

The steps below assume the default paths of the role and a RocksDB store.
Adapt the target store definition for PostgreSQL, MySQL or FoundationDB.

1. Run Stalwart 0.16.27 with the previous release of the role
   (`stalwart_version: "0.16.27"`).

2. On the server, install stalwart-migrate and record the migration answers.
   `prepare` is interactive and needs a terminal:

   ```sh
   curl --proto '=https' --tlsv1.2 -LsSf https://github.com/stalwartlabs/stalwart-migrate/releases/latest/download/stalwart-migrate-installer.sh | sh
   stalwart-migrate prepare \
     --source /opt/stalwart/etc/config.json \
     --state /var/lib/stalwart-migrate
   ```

   The state directory holds the answers, the reports and what `rollback`
   needs: keep it until 0.16 is retired.

3. Describe the new, empty target store in its own file, for example
   `/opt/stalwart/etc/config-v1.json`:

   ```json
   {
     "@type": "RocksDb",
     "path": "/opt/stalwart/data-v1"
   }
   ```

4. Stop Stalwart and run the final copy:

   ```sh
   systemctl stop stalwart
   stalwart-migrate run --final --yes \
     --source /opt/stalwart/etc/config.json \
     --target /opt/stalwart/etc/config-v1.json \
     --state /var/lib/stalwart-migrate \
     --owner "$(id -u stalwart):$(id -g stalwart)"
   ```

   Review `/var/lib/stalwart-migrate/final-report.txt` before going further.

5. Update the inventory and run this release of the role:

   ```yaml
   stalwart_version: "1.2.2"
   stalwart_store_migrated: true
   stalwart_data_store:
     "@type": "RocksDb"
     path: "/opt/stalwart/data-v1"
   ```

   - Rename the `tlsImplicit` listener option to `implicitTls` in
     `stalwart_server_listeners` and `stalwart_additional_configs`; the role
     refuses `tlsImplicit` on 1.x.
   - Remove `/opt/stalwart/etc/.bootstrapped` so the declarative plan is
     applied to the new store.

The old data directory is left untouched. To go back to 0.16, follow the
upstream [rollback procedure](https://github.com/stalwartlabs/stalwart-migrate#rolling-back-to-v016),
then run the previous release of the role with `stalwart_store_migrated: true`
and `stalwart_data_store` pointing to the 0.16 store.
