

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

## 🤔 Features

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

## 🔥 Version Introduction

* [v2.1.1](https://github.com/radondb/radondb-clickhouse-operator/releases/tag/chronus-v2.1.1)

* [v2.1.0](https://github.com/radondb/radondb-clickhouse-operator/releases/tag/chronus-2.1)

* [v2.0.0](https://github.com/radondb/radondb-clickhouse-operator/releases/tag/chronus-2.0)


       
