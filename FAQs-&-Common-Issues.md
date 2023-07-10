# Frequently Asked Questions (FAQs)
Here you'll find some of the most frequently asked questions for Tornado S3 Sync.

### What S3-compatible object storage providers are currently supported?
As of writing (_July 10, 2023_), known supported S3-compatible object storage providers include:
* [Amazon S3](https://aws.amazon.com/s3/)
* [Backblaze B2](https://www.backblaze.com/b2/cloud-storage.html)
* [DigitalOcean Spaces](https://www.digitalocean.com/products/spaces)
* [Scaleway Object Storage](https://www.scaleway.com/en/object-storage/)

When first configuring your Tornado S3 Sync application, you'll also have the option to select `Other` as an your S3 provider, however we cannot guarantee your object storage provider of choice will be supported. Often times S3-compatible object storage providers are incompatible due to differences between implementations of the S3 standard. If you _do_ come across an unsupported S3-compatible object storage provider and would like to see it supported in a future release, please feel free to [open an issue with us](https://github.com/tornado-s3-sync/support/issues)!

### How do I get started?
[Follow the _Getting Started_ guide in the Tornado S3 Sync wiki](https://github.com/tornado-s3-sync/docs/wiki/Getting-Started).

### How do my files get from my machine to my S3-compatible object storage provider?
Tornado S3 Sync uses [Adam Fowler's Soto Project (`github/soto-project`)](https://github.com/soto-project/soto) to make API calls against Amazon's published REST APIs. Specifically, Tornado S3 Sync makes calls to AWS to perform [S3 `sync` actions](https://docs.aws.amazon.com/cli/latest/reference/s3/sync.html).

### Do you collect any data on me, or what I am uploading?
**Never.** Frankly, we don't care what you're uploading into your S3-compatible object storage providers. Our policy is that your data is _your data_. See our [privacy policy](https://privacy.tornados3.com) for more information.

### Is there any way for me to down my files from my S3-compatible object storage provider after they have been synced via Tornado?
**Yes!** As of Tornado S3 Sync version `0.10.0`, users can click the `Download Objects` button from their menu bar to download the objects in their current S3 path to the selected directory on their local machine. For more information, see the [Getting Started](https://github.com/tornado-s3-sync/docs/wiki/Getting-Started) section of the wiki.

# Common Issues
Below are some common issues users may experience while using Tornado S3 Sync:

### My files are not syncing!
If you find that your files are not syncing, please verify the following:
* Verify your IAM User / Role has the correct permissions to put objects into your selected S3 bucket
* Verify your `S3 Bucket Region` matches the region of your selected `S3 Bucket`
* Verify you have entered the correct `Bucket Path`
* Verify you have selected the correct `Sync Directory`
* If you are on a slower internet connection, or are syncing a large amount of data, verify you are using a long enough S3 client timeout (default is 300 seconds)
* Verify you have saved your settings via the `Save Settings` button in the Settings menu
* Verify you have clicked `Sync Now` after saving your settings

### I keep having to select my local directory! 
If you have recently restarted the Tornado S3 Sync application, this is expected behavior. Unfortunately, due to the nature of MacOS' filesystem, we are unable to persist Tornado S3's access to your selected directory on application restarts. 

Fortunately, however, once you have set your local path, as long as you do not quit Tornado S3 Sync, you will not have to select your directory upon subsequent syncs!