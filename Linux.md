# Linux

## Commands

### Processes

- kill all python processes: `pkill -f "python"` or `for pid in $(ps -C python -o pid=); do kill -9 $pid ; done`
- kill all processes for user: `pkill -u <username>`
- sort Linux ‘ps’ output by memory (RAM), from high to low: `ps aux --sort -rss`
- get PID from search in the process command + args: `pgrep -f "string"`
- process information from PID: `ps -p $PID -o pid,vsz=MEMORY -o user,group=GROUP -o comm,args=ARGS`
- debugging: `pstack <pid>`
- convert all uppercase filenames to lowercase: `rename 'y/A-Z/a-z/' *`
- rename using find: `find / -type f -name 'howtouselinux*' -exec mv {} {}_renamed \;`
- rename all *.bak file as *.txt: `rename .bak .txt *.bak`
- list services: `systemctl list-units --type=service`


### SSH

- generate ssh keys: `ssh-keygen`
- copy ssh key to another hosts to login without password: `ssh-copy-id -i .ssh/id_rsa.pub user@target-machine.com`

### Users

- add user to sudo users: `sudo usermod -a -G sudo <username>`

### Grep

- grep for precise string: `grep -r -w -o <string> .`

### Systemd

- auto start service at boot: `sudo systemctl enable application.service`
- check logs: `sudo journalctl -u application.service`

### Disk

- check space in use: `df -h`
- check inodes in use: `df -ih`
- list disks: `lsblk`
- determine whether there is a file system on the volume: `sudo file -s /dev/sdc`. If the output shows simply data there is no file system on the device. and you must create one
- create a file system on the volume: `sudo mkfs -t xfs /dev/sdc`

### Utils

- split file in 4G chunks `split -b 4096m CentOS7.tgz CentOS7.tgz-split-`
- combine splitted file - double question marks(??) match any two-character extension in the file name:	`cat CentOS7.tgz-split-?? > CentOS7.tgz`
- remove CTRL+M: `sed -e "s/\r//g" file > newfile`
- apply command to all files `.h` in the folder: `for file in *.h; do <command> $file; done`

### Date

- yesterday date: yesterday=$(date -v-1d +"%Y-%m-%d")

## Scripts

- make the parent process wait for its child:

```bash
sleep 30 &
wait $!
```

- iterate all lines of a file:

```bash
while read p; do
  echo $p
done <file.txt
```

- for loop: `for i in {1..3}; do echo 'hello'; done`


## Curl

- data from file: `curl -X POST localhost:8080/admin/schema -d '@schema.graphql'`
- authentication: `curl -u user:pass -O ftp://remote_url/file-to-download.zip`

## Wget

- follow original filename: `wget --content-disposition $url`

### GraphQL

- query: `curl --request POST -v -d '{"query": "query {profile {id name} }"}' http://localhost:8080/v1/graphql`
- mutation with variables: `curl -H "X-Hasura-Admin-Secret:hasura-admin-secret" --data '{ "query" : "mutation Login($username: String!) { Login(loginParams: {password: $username, username: $username}) { token } }", "variables": { "username" : "test1" }}' http://127.0.0.1:8080/v1/graphql`

### Prometheus

- query for errors: `curl -g 'localhost:9090/api/v1/query?' --data-urlencode 'query=metric{result="error"}' | jq`
- pushgateway: `echo "metric 1.0" | curl --data-binary @- http://localhost:9091/metrics/job/job_name`

### Elasticsearch

- `curl http://127.0.0.1:9200/_cat/indices`
- `curl http://localhost:9200/_aliases`
- `curl -XGET http://localhost:9200/index/_search?pretty=true&q=*:*`
- `curl -XGET "localhost:9200/index?pretty=true"`
- `curl -XGET 'http://localhost:9200/_cluster/health?level=indices'`

### Telegraf

- `curl -u user:password -G 'https://host:port/query?db=telegraf&pretty=true' --data-urlencode 'q=show measurements'`

## Vi

- delete all lines `:1,$d`
- display line numbers: `set number`
- enable syntax highlighting: `syntax on`
- highlight the current line: `set cursorline`
- yaml settings	in ~./vimrc - append the following lines:

```text
set nu
set ic
set expandtab
set shiftwidth=2
set tabstop=2
```

## Networking

### Tcpdump

- `sudo tcpdump -i eth0 'tcp port 8080' -nnvXSs 0`
- `sudo tcpdump -i lo -s 65535 -A port 8080 -w /tmp/trace.cap`
- `tcpdump -i eth0 dst platform.clickatell.com`

## Docker

- run as non root user: `sudo groupadd docker; sudo usermod -aG docker $USER`
- remove unused data: `docker system prune -a`
- remove all unused local volumes: `docker volume prune -f`
- remove dangling images: `docker rmi $(docker images --filter "dangling=true" -q --no-trunc)`
- run as daemon and restart automatically: `docker run -d --restart=always -v $PWD/telegraf.conf:/etc/telegraf/telegraf.conf:ro telegraf`


## Kubernetes

### Pods

- create pod spec: `kubectl run podname --image=busybox -o yaml --dry-run=client --command sleep 4800\; > pod.yaml`
- get pods with "Running" status: `kubectl get pods --field-selector=status.phase=Running`
- get pods with status "!Running": `kubectl get pods --field-selector=status.phase!=Runnig`
- *DEBUGGING* - get pods with status "!Succeeded": `kubectl get pods --field-selector=status.phase!=Succeeded`
- force delete: `kubectl delete pod nginx-0 --grace-period=0 --force`
- after force deleting a pod, it might stay in an Unknown state, so a patch to the API server will delete the entry: `kubectl patch pod nginx-0 -p '{"metadata":{"finalizers":null}}'`

- check the resources section within the pod’s spec.containers: `kubectl explain pod.spec.containers.resources`

### Dashboard

- login to localhost:12345: `kubectl port-forward svc/kubernetes-dashboard  -n kubernetes-dashboard 12345:80`
  - to get the auth token:
   1. list the service accounts: `kubectl get serviceaccounts`
   2. get the target service account and check the secret name: ` kubectl get serviceaccounts user -o yaml`
   3. get the secret: `kubectl get secrets gian-token-ghh4l -o yaml`
   4. decode the token section: `echo -n token | base64 -d`
