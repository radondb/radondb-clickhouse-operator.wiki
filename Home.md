

👋 Welcome to the radondb-clickhouse-kubernetes Wiki! 👋

---

## 📖  Introduction

[ClickHouse](https://clickhouse.tech/) is a column-oriented database management system (DBMS) for online analytical processing of queries (OLAP).

[RadonDB ClickHouse](https://github.com/radondb/clickhouse/tree/chronus-21.1.3.32) is an open-source, cloud-native, highly availability cluster solutions based on [ClickHouse](https://clickhouse.tech/) and [ClickHouse Operator](https://github.com/Altinity/clickhouse-operator). RadonDB ClickHouse Kubernetes is committed to creating ClickHouse clusters on Kubernetes quickly and easily.

- Provide  features such as high availability, PB storage, real-time analytical, architectural stability  and scalability.
- Milliseconds of hundreds of billions data query performance, and support custom graphical rendering of query results.
- Provide visual cluster management functions, including online horizontal scaling, parameter optimization and account management.
- Provide advanced cluster management functions, including data redistribution.
- Provide functions such as automatic backup and alarm monitoring.

## 🔥 Features

The RadonDB ClickHouse Operator for Kubernetes currently provides the following:

- Creates ClickHouse clusters based on Custom Resource [specification][https://github.com/radondb/radondb-clickhouse-operator/blob/master/docs/chi-examples/99-clickhouseinstallation-max.yaml] provided
- Customized storage provisioning (VolumeClaim templates)
- Customized pod templates
- Customized service templates for endpoints
- ClickHouse configuration and settings (including Zookeeper integration)
- Flexible templating
- ClickHouse cluster scaling including automatic schema propagation
- ClickHouse version upgrades
- Exporting ClickHouse metrics to Prometheus

## 🤔️ Guide Manual

### Introduction
* [Persistent Volumes and ZooKeeper](https://github.com/radondb/radondb-clickhouse-operator/tree/master/docs/introduction.md)
* [Architecture](https://github.com/radondb/radondb-clickhouse-operator/tree/master/docs/architecture.md)
* [Operator Configuration in Details](https://github.com/radondb/radondb-clickhouse-operator/tree/master/docs/operator_configuration.md)
* [Storage](https://github.com/radondb/radondb-clickhouse-operator/tree/master/docs/storage.md)

### Quick Start

* [Quick Start](https://github.com/radondb/radondb-clickhouse-operator/tree/master/docs/quick_start.md)

### RadonDB ClickHouse Operator

* [How to Install Operator in Details](https://github.com/radondb/radondb-clickhouse-operator/tree/master/docs/operator_installation_details.md)
* [How to Upgrade Operator to A Different Version](https://github.com/radondb/radondb-clickhouse-operator/tree/master/docs/operator_upgrade.md)
* [How to Build Operator from Sources](https://github.com/radondb/radondb-clickhouse-operator/tree/master/docs/operator_build_from_sources.md)
* [Custom Resource Definition in Details](https://github.com/radondb/radondb-clickhouse-operator/tree/master/docs/custom_resource_explained.md)
* [How Operator Handles ClickHouse's Config Errors](https://github.com/radondb/radondb-clickhouse-operator/tree/master/docs/clickhouse_config_errors_handling.md)
* [How Operator Migrates Schema during Cluster Resize](https://github.com/radondb/radondb-clickhouse-operator/tree/master/docs/schema_migration.md)

### Installation

* [How to Set Up ZooKeeper](https://github.com/radondb/radondb-clickhouse-operator/tree/master/docs/zookeeper_setup.md)
* [How to Set Up Replication](https://github.com/radondb/radondb-clickhouse-operator/tree/master/docs/replication_setup.md)
* [How to Add Replication](https://github.com/radondb/radondb-clickhouse-operator/tree/master/docs/chi_update_add_replication.md)
* [How to Update Version](https://github.com/radondb/radondb-clickhouse-operator/tree/master/docs/chi_update_clickhouse_version.md)

### Monitor

* [How to Set Up Monitoring](https://github.com/radondb/radondb-clickhouse-operator/tree/master/docs/monitoring_setup.md)
* [How to Set Up Prometheus](https://github.com/radondb/radondb-clickhouse-operator/tree/master/docs/prometheus_setup.md)
* [How to Set Up Grafana](https://github.com/radondb/radondb-clickhouse-operator/tree/master/docs/grafana_setup.md)

### Backup and Restore

* [How to Backup and Restore RadonDB ClickHouse Cluster](https://github.com/radondb/radondb-clickhouse-operator/tree/master/docs/clickhouse_backup_and_restore.md)

### Others

* [How to Set up Cluster Access](https://github.com/radondb/radondb-clickhouse-operator/tree/master/docs/k8s_cluster_access.md)

## 🔥 Version Introduction

* [v2.1.1](https://github.com/radondb/radondb-clickhouse-operator/releases/tag/chronus-v2.1.1)

* [v2.1.0](https://github.com/radondb/radondb-clickhouse-operator/releases/tag/chronus-2.1)

* [v2.0.0](https://github.com/radondb/radondb-clickhouse-operator/releases/tag/chronus-2.0)


       
