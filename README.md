# Scanners

This is a public repo of scanners for [Gage](https://github.com/gageml/gage).

To use a scanner, first install Gage:

```shell
curl -fsSL https://gage.io/install.sh | sh
```

Run init (interactive with confirm before applying changes):

```shell
gage init
```

Install the scanner you want to run:

```shell
gage scanner install <name>
```

Run the scanner:

```shell
gage scan -s <name>
```
