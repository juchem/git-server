from https://stackoverflow.com/a/3583114/1284956:
> I wrote a post-commit hook for just this purpose. The hook itself is simple; just add a file named post-commit to your .git/hooks/ directory with the following contents:
> 
> git push my_remote
> The post-commit file should be executable. Also make sure that you add a suitable remote repository with the name my_remote for this this hook to work.
> 
> I also made a symlink named post-merge that points to post-commit. This is optional. If you do this you'll auto-sync after merges as well.
> 
> UPDATE: If you want to ensure that your server, and your mirror do not get out of sync, and ensure that all branches are also backed up, your post-commit hook can use:
> 
> git push my_remote -f --mirror



Here's a comprehensive guide to setting up a highly available Git server with standby replicas and read-only slaves:

## Architecture Overview

```
                    ┌─────────────┐
                    │  Load       │
                    │  Balancer   │
                    └──────┬──────┘
                           │
              ┌────────────┼────────────┐
              │            │            │
       ┌──────▼─────┐      │     ┌──────▼─────┐
       │  Primary   │      │     │  Read-Only │
       │  (Active)  │      │     │   Slave 1  │
       └──────┬─────┘      │     └────────────┘
              │            │
       ┌──────▼─────┐  ┌───▼────────┐
       │  Hot       │  │  Read-Only │
       │  Standby   │  │   Slave 2  │
       └────────────┘  └────────────┘
```

---

## Option 1: Gitolite + DRBD (Traditional)

**Best for:** On-premise, full control, low cost

### Primary + Standby with DRBD
```bash
# On both primary and standby nodes
apt-get install drbd-utils

# /etc/drbd.d/git.res
resource git-data {
  protocol C;  # Synchronous replication
  
  on primary-node {
    device    /dev/drbd0;
    disk      /dev/sdb1;
    address   10.0.0.1:7789;
    meta-disk internal;
  }
  on standby-node {
    device    /dev/drbd0;
    disk      /dev/sdb1;
    address   10.0.0.2:7789;
    meta-disk internal;
  }
}
```

```bash
# Initialize DRBD on both nodes
drbdadm create-md git-data
drbdadm up git-data

# On primary only — force initial sync
drbdadm primary --force git-data
mkfs.ext4 /dev/drbd0
mount /dev/drbd0 /srv/git
```

### Keepalived for automatic failover
```bash
# /etc/keepalived/keepalived.conf (primary)
vrrp_instance GIT_VIP {
    state MASTER
    interface eth0
    virtual_router_id 51
    priority 100
    advert_int 1

    authentication {
        auth_type PASS
        auth_pass secret123
    }

    virtual_ipaddress {
        10.0.0.100/24  # Floating VIP clients connect to
    }

    notify_master "/usr/local/bin/promote-git-primary.sh"
    notify_backup "/usr/local/bin/demote-git-primary.sh"
}
```

---

## Option 2: GitLab with Geo (Enterprise-Grade)

**Best for:** Teams needing a full platform with built-in HA

```ruby
# /etc/gitlab/gitlab.rb — Primary site
gitlab_rails['db_key_base'] = 'your-secret-key'

# Enable Geo primary
geo_primary_role['enable'] = true

# PostgreSQL with replication
postgresql['enable'] = true
postgresql['sql_replication_user'] = 'gitlab_replicator'
postgresql['md5_auth_cidr_addresses'] = ['10.0.0.0/24']
```

```ruby
# /etc/gitlab/gitlab.rb — Geo Secondary (read replica)
geo_secondary_role['enable'] = true

gitlab_rails['geo_node_name'] = 'secondary-site'

# Point to primary's database
geo_postgresql['enable'] = true
gitlab_rails['db_host'] = '10.0.0.1'
```

```bash
# On primary: add secondary node
gitlab-rake geo:set_secondary_as_primary  # when failing over
gitlab-ctl reconfigure
```

---

## Option 3: Gitea with MySQL Group Replication (Lightweight)

**Best for:** Small-to-medium teams wanting simplicity

### MySQL Group Replication setup
```sql
-- On all nodes
SET SQL_LOG_BIN=0;
CREATE USER 'repl'@'%' IDENTIFIED BY 'password';
GRANT REPLICATION SLAVE ON *.* TO 'repl'@'%';
SET SQL_LOG_BIN=1;

-- /etc/mysql/mysql.conf.d/mysqld.cnf
[mysqld]
server-id = 1  # unique per node
gtid_mode = ON
enforce_gtid_consistency = ON
plugin-load-add = group_replication.so
group_replication_group_name = "aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee"
group_replication_start_on_boot = OFF
group_replication_local_address = "10.0.0.1:33061"
group_replication_group_seeds = "10.0.0.1:33061,10.0.0.2:33061,10.0.0.3:33061"
group_replication_single_primary_mode = ON
```

```yaml
# docker-compose.yml for Gitea cluster
version: '3.8'
services:
  gitea-primary:
    image: gitea/gitea:latest
    environment:
      - DB_TYPE=mysql
      - DB_HOST=mysql-primary:3306
      - DB_NAME=gitea
      - DB_USER=gitea
      - DB_PASSWD=secret
    volumes:
      - gitea-data:/data
    ports:
      - "3000:3000"
      - "22:22"

  gitea-replica:
    image: gitea/gitea:latest
    environment:
      - DB_TYPE=mysql
      - DB_HOST=mysql-replica:3306  # read replica
      - DB_NAME=gitea
      - DB_USER=gitea
      - DB_PASSWD=secret
      - RUN_MODE=replica
    volumes:
      - gitea-data:/data:ro  # shared storage, read-only
```

---

## Option 4: Pure Git with rsync Slaves (Simple)

**Best for:** Simple read-replica mirrors without a full platform

```bash
# /usr/local/bin/git-mirror-sync.sh — runs on each slave
#!/bin/bash
PRIMARY="git@10.0.0.1"
REPOS_DIR="/srv/git"
LOG="/var/log/git-mirror.log"

sync_repo() {
    local repo=$1
    if [ -d "$REPOS_DIR/$repo" ]; then
        # Update existing mirror
        cd "$REPOS_DIR/$repo"
        git remote update --prune 2>> $LOG
    else
        # Clone as bare mirror
        git clone --mirror "$PRIMARY:$repo" "$REPOS_DIR/$repo" 2>> $LOG
    fi
}

# Sync all repos from primary
ssh $PRIMARY "find /srv/git -name '*.git' -type d" | while read repo; do
    sync_repo $(basename $repo)
done
```

```bash
# Cron job on slaves (every 5 minutes)
*/5 * * * * /usr/local/bin/git-mirror-sync.sh

# Or use git's built-in hooks on primary
# /srv/git/repo.git/hooks/post-receive
#!/bin/bash
for slave in 10.0.0.3 10.0.0.4; do
    ssh git@$slave "cd /srv/git/repo.git && git fetch origin" &
done
```

---

## HAProxy for Read/Write Splitting

```haproxy
# /etc/haproxy/haproxy.cfg
frontend git_ssh
    bind *:22
    mode tcp
    use_backend git_primary

frontend git_http
    bind *:80
    mode http
    # Route writes to primary, reads to slaves
    acl is_push path_beg /info/refs?service=git-receive-pack
    acl is_push path_beg /git-receive-pack
    use_backend git_primary if is_push
    default_backend git_slaves

backend git_primary
    mode tcp
    server primary 10.0.0.1:2222 check

backend git_slaves
    mode http
    balance roundrobin
    server slave1 10.0.0.3:80 check
    server slave2 10.0.0.4:80 check
    server primary 10.0.0.1:80 check backup  # fallback
```

---

## Key Recommendations

| Scenario | Best Choice |
|---|---|
| Enterprise / full platform | **GitLab with Geo** |
| Lightweight self-hosted | **Gitea + MySQL Group Replication** |
| On-prem with tight control | **Gitolite + DRBD + Keepalived** |
| Simple mirrors only | **Pure Git + post-receive hooks** |

**Critical best practices:**
- Always use a **floating VIP** (via Keepalived/Pacemaker) so clients don't need reconfiguration on failover
- Store repos on **shared or replicated storage** (DRBD, Ceph, NFS+DRBD) — not just the database
- Set up **monitoring** (Prometheus + Alertmanager) to detect replication lag
- Test failover **regularly** — at least quarterly
- Use **SSH host key synchronization** so clients don't get warnings after failover
