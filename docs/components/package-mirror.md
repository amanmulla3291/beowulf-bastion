# Local Package Mirror

HTTP repository on the Master (port 8080), reachable from the HPC and management subnets.

Built with `reposync`, `createrepo` and Apache HTTP Server. It reduces dependence on external repositories during worker installs. It is a package-distribution service, **not** an automatic deployment system.
