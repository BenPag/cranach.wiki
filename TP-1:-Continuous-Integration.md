## Stages

Dynamischer Stageansatz: Jeder PR/Branch erhält eine eigene Stage nach einem Namingpattern. Sammlung aller aktiven Stages auf [cranach.pagelsdorf.de](https://cranach.pagelsdorf.de).

#### develop / branch
* Entwicklungsstage außerhalb von Localhost
* Kollaboratives Arbeiten und gemeinsames Bearbeiten von Bugs
* Team-intern

#### pr
* Bereitstellung von Code Reviews und PRs
* Gleicher Stand für jeden ohne selbst klonen zu müssen
* Team-intern

#### master
* Bereitstellung von Teilreleases/Releases
* Nutzung für Präsentationen, UX-Tests und die finale Abgabe 
 
## Deployment
* Vermeidung von Docker (Performance und Speicher)
* Auslieferung über S3-Buckets
* Nutzung der AWS CLI zum Deployment
* Logging via AWS Cloudwatch

## Build Pipeline
1. ESLint
1. Testing
1. Minify JS _(nur auf PROD)_
1. Build als statisches HTML
1. Packen als zip

## Github Integration

Jenkins Github Plugin -> Hook auf Erstellung von PRs und Branches.

## CI Tool
* Jenkins @ dev.pagelsdorf.de

### Jenkins
* Open source
* Große Community
* Viele Plugins
* Kann selbst gehostet werden
* Unterstützt git
* Ist gut dokumentiert
* Jenkins BlueOcean
