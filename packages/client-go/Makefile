.SHELLFLAGS += -x -e
PWD = $(shell pwd)
UID = $(shell id -u)
GID = $(shell id -g)

include ../../scripts/make/container.mk

build:
	rm -rf "${PWD}"/*.go
	$(CONTAINER_COMPOSE) run --rm --user "${UID}:${GID}" gen \
		generate \
		-i /schema.yml \
		-g go \
		-o local \
		-c /local/config.yaml
	rm -rf "${PWD}/.openapi-generator"
	go fmt .
