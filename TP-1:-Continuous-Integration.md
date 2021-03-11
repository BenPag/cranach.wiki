## Stages

#### DEV
* Entwicklungsstage außerhalb von Localhost
* Kollaboratives Arbeiten und gemeinsames Bearbeiten von Bugs
* Team-intern

#### Review
* Bereitstellung von Code Reviews und PRs
* Gleicher Stand für jeden ohne selbst klonen zu müssen
* Team-intern

#### Live
* Bereitstellung von Teilreleases/Releases
* Nutzung für Präsentationen, UX-Tests und die finale Abgabe 
 
## Deployment
* Vermeidung von Docker (Performance und Speicher)
* Auslieferung über S3-Buckets
* Nutzung der AWS CLI zum Deployment
* Logging via Cloudwatch

## Build Pipeline
1. ESLint
1. Minify JS _(nur auf PROD)_
1. Build als statisches HTML
1. Packen als zip

## Github Integration

#### Vorgehen bei gemergten Pull Requests
* Build und Deployment des gemergten Code via Github Action auf Live

### ggf: Feature-Stages per Command
* npm Skript, um aktuellen Branch als Stage auszurollen
* Jedes feature hat eine eigene Stage zur Präsentation -> könnte Review-Branch ersetzen

## CI Tool
* Jenkins @ dev.pagelsdorf.de

### Jenkins
* open source and free to use
* large community
* many plugins
* self-host option
* Support multiply VCS
* has a documentation
* Jenkins BlueOcean
* Have to use a lot of plugins
