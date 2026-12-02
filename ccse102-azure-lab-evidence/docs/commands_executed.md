# Commands executed (in order), run from the `lab/` folder of the ICDFA student package

## Lab 01 - Governance and RBAC
```bash
python3 azlocal.py init
python3 azlocal.py group create rg-icdfa-lab --owner Student --environment training
python3 azlocal.py group list
python3 azlocal.py access assign analyst Reader group:rg-icdfa-lab
python3 azlocal.py access check analyst write group:rg-icdfa-lab
python3 azlocal.py --actor analyst vm create denied-demo --group rg-icdfa-lab
python3 azlocal.py group lock rg-icdfa-lab
python3 azlocal.py policy
python3 azlocal.py group unlock rg-icdfa-lab
python3 azlocal.py monitor logs --limit 12
```
## Lab 02 - Compute, NSG, real Linux service
```bash
python3 azlocal.py vm create vm-demo --group rg-icdfa-lab --size B1s
python3 azlocal.py vm start vm-demo
python3 azlocal.py vm list
python3 azlocal.py nsg create nsg-demo --group rg-icdfa-lab
python3 azlocal.py nsg rule nsg-demo --source 192.168.56.0/24 --port 22 --decision allow --priority 100
python3 azlocal.py nsg test nsg-demo --source 192.168.56.20 --port 22
python3 azlocal.py nsg test nsg-demo --source 203.0.113.20 --port 22
python3 azlocal.py nsg rule nsg-demo --source 0.0.0.0/0 --port 22 --decision allow --priority 200
python3 azlocal.py policy
python3 azlocal.py nsg test nsg-demo --source 203.0.113.20 --port 22
python3 azlocal.py nsg remove nsg-demo --priority 200
python3 azlocal.py policy
python3 azlocal.py nsg test nsg-demo --source 203.0.113.20 --port 22
# terminal 1
python3 scripts/health_service.py --port 8088
# terminal 2
curl -i http://127.0.0.1:8088/health
curl -i http://127.0.0.1:8088/metrics
ss -ltn | grep 8088
ps aux | grep health_service | grep -v grep
```
## Lab 03 - Storage, integrity, recovery
```bash
python3 azlocal.py storage create sticdfalab --group rg-icdfa-lab
python3 azlocal.py storage set sticdfalab --public-access true --https-only false
python3 azlocal.py policy
python3 azlocal.py storage set sticdfalab --public-access false --https-only true
python3 azlocal.py policy
python3 azlocal.py blob upload sticdfalab operations-file --file samples/operations_data.txt
sha256sum samples/operations_data.txt
python3 azlocal.py blob verify sticdfalab operations-file
python3 azlocal.py blob list sticdfalab
python3 azlocal.py backup create known-good
sha256sum workspace/backups/known-good.json
python3 azlocal.py vm stop vm-demo
python3 azlocal.py vm list
python3 azlocal.py backup restore known-good
python3 azlocal.py backup restore known-good --confirm
python3 azlocal.py vm list
```
## Lab 04 - Monitoring and assurance
```bash
python3 azlocal.py monitor rule high-cpu --threshold 85
python3 azlocal.py monitor sample          # run once only
python3 azlocal.py monitor alerts
python3 azlocal.py monitor logs --limit 25
python3 azlocal.py policy
python3 azlocal.py group list
python3 azlocal.py nsg list
mkdir -p evidence
python3 azlocal.py report --output evidence/cloud_operations_report.json
sha256sum evidence/cloud_operations_report.json
# optional probe in a throwaway workspace
export CCSE102_HOME=/tmp/ccse_probe
python3 azlocal.py init
python3 azlocal.py group create rg-x --owner a --environment t
python3 azlocal.py vm create v1 --group rg-x
python3 azlocal.py --actor student-admin vm start v1
unset CCSE102_HOME
```
