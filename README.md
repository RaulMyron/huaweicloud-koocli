# huaweicloud-koocli
Tries to help folks with the Huawei Cloud KooCli

## Ubuntu

Take a look into the the [Documentation](https://support.huaweicloud.com/intl/en-us/qs-hcli/hcli_02_003_02.html), but if not, try this step by step.

```shell
# Install
sudo curl -sSL http://ap-southeast-3-hwcloudcli.obs.ap-southeast-3.myhuaweicloud.com/cli/latest/hcloud_install.sh -o ./hcloud_install.sh && sudo bash ./hcloud_install.sh

# See if it's alive 
hcloud version

# Start configuration
hcloud configure show

# it will ask ak, sk and region (for br: sa-brazil-1)

# As I'm in Brazil I needed better timeouts, so:
hcloud configure set --connect-timeout=60 --read-timeout=120 --retry-count=3 
# or
#hcloud configure set --connect-timeout=90 --read-timeout=180 --retry-count=5
```

## Windows

At first, download the documentation into [Documentation](https://support.huaweicloud.com/intl/en-us/qs-hcli/hcli_02_003_01.html) or [Directly Download the .exe](https://ap-southeast-3-hwcloudcli.obs.ap-southeast-3.myhuaweicloud.com/cli/latest/huaweicloud-cli-windows-amd64.zip)

After this, I recommend you add it to the environment variables. I left mine into `C:\huaweicloud-cli`, so you should just add into a new user variable, add inside of the path the .exe path.

```batch
# See if it's alive 
hcloud version

# Start configuration
hcloud configure show

# it will ask ak, sk and region (for br: sa-brazil-1)

# As I'm in Brazil I needed better timeouts, so:
hcloud configure set --connect-timeout=60 --read-timeout=120 --retry-count=3
# or
#hcloud configure set --connect-timeout=90 --read-timeout=180 --retry-count=5
```

## Now checking if it's working 
