# CircleCI

La configuration est au maximum du côté de la plateforme pour ne pas avoir à modifier le dépôt si une modification est nécessaire.

## YAML
`circleci.yml`
```yaml
machine:
    timezone: Europe/Paris
    environment:
        exe: minicoin
        tests: files_tests.txt

dependencies:
    pre:
        - sudo apt-get update
        - sudo apt-get --assume-yes install flex bison gcc g++ make build-essential
        - git config --global core.autocrlf input
    override:
        - make
    post:
        - make clean

test:
   override:
       - echo "$exe"; if [ ! -f "$exe" ]; then echo "Executable not found."; exit 1; fi
       - echo "$tests"; if [ ! -f "$tests" ]; then echo "Test not found."; exit 1; fi
       - while IFS= read -r line; do echo ">>> $line <<<"; $exe -f "$line"; code=$?; if [ ! $code -eq 0 ]; then exit $?; fi; echo ""; done < "$tests"
```
