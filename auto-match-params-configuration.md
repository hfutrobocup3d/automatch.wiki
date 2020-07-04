in `params.yaml`, params string as follows
```yaml
basedir: /home/shan/2019
mainteam: HFUTEngine

masterHost: 172.17.0.1
masterPort: 8000

retrywait: 30

# choose: [sequent, random]
choose: sequent
record-fn: output.txt
```

`basedir` means where binary codes in

`mainteam` means always run match between `mainteam` with others, if left `null`, match between all teams in turn(TODO)

`masterHost` means where master node binded host, default `172.17.0.1`

`masterPort` means where master node binded port, default `8000`

`retrywait` connection error retry interval

`choose` approach to iter opp-teams, `sequent` means sequential choice. `random` just randomly chooce

`record-fn` file to record match result