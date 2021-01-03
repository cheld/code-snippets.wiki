apiVersion: v2
name: harissa-release
description: A Helm chart for Harissa Release
home: https://git.dzbank.vrnet/harissa/harissa-umbrella-chart
maintainers:
- email: xinfeng.chen.extern_ohne_vollmacht@dzbank.de
  name: Xinfeng Chen
  email: marcus.bassermann@dzbank.de
  name: Marcus Bassermann
type: application
version: 1.1.0
appVersion:  1.0.5
dependencies:
  - name: aggregation-service
    version: 1.4.0-SNAPSHOT
    repository: https://dfvvp01ciops.dzbank.vrnet/artifactory/helm-all/
    tags:
      - ft2
  - name: assignment-service
    version: 1.4.0-SNAPSHOT
    repository: https://dfvvp01ciops.dzbank.vrnet/artifactory/helm-all/
    tags:
      - ft2
  - name: calculation-service
    version: 1.4.0-SNAPSHOT
    repository: https://dfvvp01ciops.dzbank.vrnet/artifactory/helm-all/
    tags:
      - ft2
  - name: context-service
    version: 0.1.8-SNAPSHOT
    repository: https://dfvvp01ciops.dzbank.vrnet/artifactory/helm-all/
    tags:
      - ft1
  - name: gateway-service
    version: 0.9.15-SNAPSHOT
    repository: https://dfvvp01ciops.dzbank.vrnet/artifactory/helm-all/
    tags:
      - ft1
  - name: gui-shell
    version: 0.3.15-SNAPSHOT
    repository: https://dfvvp01ciops.dzbank.vrnet/artifactory/helm-all/
    tags:
      - ft1
  - name: marketdatadefinition-service
    version: 1.4.0-SNAPSHOT
    repository: https://dfvvp01ciops.dzbank.vrnet/artifactory/helm-all/
    tags:
      - ft2
  - name: model-service
    version: 1.4.0-SNAPSHOT
    repository: https://dfvvp01ciops.dzbank.vrnet/artifactory/helm-all/
    tags:
      - ft2
  - name: pipelines-service
    version: 0.0.18-SNAPSHOT
    repository: https://dfvvp01ciops.dzbank.vrnet/artifactory/helm-all/
    tags:
      - ft1
  - name: scenario-service
    version: 1.4.0-SNAPSHOT
    repository: https://dfvvp01ciops.dzbank.vrnet/artifactory/helm-all/
    tags:
      - ft2
  - name: timeseries-service
    version: 0.0.6-SNAPSHOT
    repository: https://dfvvp01ciops.dzbank.vrnet/artifactory/helm-all/
    tags:
      - ft1
  - name: trade-service
    version: 0.0.17-SNAPSHOT 
    repository: https://dfvvp01ciops.dzbank.vrnet/artifactory/helm-all/
    tags:
      - ft1
  - name: valuation-service
    version: 1.4.0-SNAPSHOT
    repository: https://dfvvp01ciops.dzbank.vrnet/artifactory/helm-all/
    tags:
      - ft2
  - name: cockpit-service 
    version: 0.0.11-SNAPSHOT
    repository: https://dfvvp01ciops.dzbank.vrnet/artifactory/helm-all/
    tags:
      - pt
