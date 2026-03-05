# Add Supplier Panel Plugin to Inventree

## Step 1: Add plugin to plugins.txt

```bash
# Option A: Edit via kubectl
kubectl exec $(kubectl get pods -l app=inventree -o jsonpath='{.items[0].metadata.name}') -- \
  bash -c 'echo "inventree-supplier-panel" >> /home/inventree/data/plugins.txt'

# Option B: Edit the file directly on NFS
# If you have access to the NFS mount, edit:
# /path/to/nfs/mount/plugins.txt
# Add line: inventree-supplier-panel
```

## Step 2: Restart Inventree to install plugin

```bash
# Restart the deployment (will install plugin on startup)
kubectl rollout restart deployment inventree-deployment
kubectl rollout restart deployment inventree-worker-deployment

# Watch the startup logs to see plugin install
kubectl logs -f -l app=inventree
```

## Step 3: Enable plugin in Inventree UI

1. Login to Inventree: https://inventree.brsoft.io
2. Go to **Admin → Plugin Settings**
3. Find "Supplier Panel" 
4. Click **Enable**
5. Configure with your Digikey credentials

## What Gets Installed

When Inventree starts up, it automatically runs:
```bash
pip install -r /home/inventree/data/plugins.txt
```

The plugin persists because:
- ✅ `plugins.txt` is on persistent NFS storage
- ✅ Plugin is reinstalled automatically on each pod start
- ✅ No custom Docker image needed
- ✅ Survives upgrades

## Benefits of This Approach

✅ **Maintainable** - Just edit one text file
✅ **Survives restarts** - Persistent storage
✅ **Version controlled** - Can track plugins.txt in git
✅ **Official method** - How Inventree is designed to work
✅ **No custom images** - Use official Inventree images

