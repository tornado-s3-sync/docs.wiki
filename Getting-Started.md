# Index
1. [Requirements](https://github.com/tornado-s3-sync/docs/wiki/Getting-Started#requirements)
1. [How-to Install Tornado S3 Sync](https://github.com/tornado-s3-sync/docs/wiki/Getting-Started#how-to-install-tornado-s3-sync)
1. [Required Settings](https://github.com/tornado-s3-sync/docs/wiki/Getting-Started#required-settings)

# Requirements
Before installing Tornado S3 Sync, there are a few prerequisites that must be met:


<details>
<summary>

### MacOS

</summary>

In order to properly use Tornado S3 Sync, you must meet the following criteria on your MacOS device:
* You **MUST** be running [MacOS Ventura `v13.0+`](https://www.apple.com/macos/ventura/)
* The signed in user **MUST** have access to the file directory Tornado S3 Sync is being told to sync from
</details>

<details>
<summary>

### Amazon Web Services (AWS)

</summary>

In order to properly use Tornado S3 Sync with AWS, you must ensure you meet the following criteria:
* You must have an active [AWS account](https://console.aws.amazon.com)
* You must have _at least_ one [Amazon S3 Bucket](https://docs.aws.amazon.com/AmazonS3/latest/userguide/create-bucket-overview.html)
* You must have an IAM User with _at least_ [programmatic access](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_users_create.html)
* You must have _at least_ the following permissions on the aforementioned Amazon S3 bucket:
    * `s3:ListBucket` - _Used in retrieving a list of available buckets for syncing via the Settings UI_
    * `s3:PutObject` - _Used for putting your local files into your S3 bucket of choice_
    * `s3:GetObject` - _Used for determining if an object needs to be synced (checks the delta between files)_
* _(Optional)_ You _may_ need additional IAM permissions to make full use of the Tornado S3 Sync application

</details>

<details>
<summary>

### Backblaze B2

</summary>
_**Coming soon**_
</details>

<details>
<summary>

### DigitalOcean Spaces

</summary>
_**Coming soon**_
</details>

<details>
<summary>

### Scaleway Object Storage

</summary>
_**Coming soon**_
</details>


# How-to Install Tornado S3 Sync
Installing Tornado S3 Sync is super simple. To get started, open up the MacOS App Store and navigate to the [Tornado S3 Sync application page](https://apps.apple.com/us/app/tornado-s3-sync/id6444950344?mt=12). From there, follow Apple's instructions on [installing purchases from the App Store on Mac](https://support.apple.com/guide/app-store/install-and-reinstall-purchased-apps-fir0fb69db23/mac).

# Required Settings
Once Tornado S3 Sync has been installed on your MacOS device, open up the application and navigate to the Tornado S3 Sync settings menu (`CMD + ,`). 
<img width="319" alt="image" src="https://github.com/tornado-s3-sync/docs/assets/44793487/221b97e4-6c14-4946-a3bf-3f811a3880fa">

Select your S3-compatible storage provider from the provided dropdown menu and click `Save Settings`

<img width="644" alt="image" src="https://github.com/tornado-s3-sync/docs/assets/44793487/3a89da3a-0155-4707-bb9b-4b3417d8869d">


Enter in your IAM credentials, and click `Save Settings`

<img width="644" alt="image" src="https://github.com/tornado-s3-sync/docs/assets/44793487/22330f68-6627-47bd-83b7-85d213751758">


Once you have entered your IAM credentials, please fill out the following sections of the `S3 Provider` menu tab:
* `S3 Bucket Region` - _Tells Tornado S3 Sync which region to attempt putting your files in S3._ | **NOTE:** The selected region **MUST** match the region that the selected S3 bucket exists in. 
* `S3 Bucket` - _Tells Tornado S3 Sync which S3 bucket to attempt putting your files into_
* `Bucket Path` - _Tells Tornado S3 Sync where within your selected S3 Bucket to put your files_
* `Delete on Sync` - _Some S3-compatible object storage providers support a functionality called `Delete on Sync`, for more information please see the `--delete` section of [this AWS CLI documentation](https://docs.aws.amazon.com/cli/latest/reference/s3/sync.html#options)
* `S3 Client Timeout` - _Tells Tornado S3 Sync how long to wait before timing out the HTTP and S3 clients created during a sync or download event_

<img width="644" alt="image" src="https://github.com/tornado-s3-sync/docs/assets/44793487/a86c5249-d828-4716-9ec3-0485928dca18">
