# Frequently Asked Questions (FAQs)
Here you'll find some of the most frequently asked questions for Tornado S3 Sync. 

### How do I get started?
[Follow the _Getting Started_ guide in the Tornado S3 Sync wiki](https://github.com/tornado-s3-sync/docs/wiki/Getting-Started).

### How do my files get from my machine to Amazon S3?
Tornado S3 Sync uses [Adam Fowler's Soto Project (`github/soto-project`)](https://github.com/soto-project/soto) to make API calls against Amazon's published REST APIs. Specifically, Tornado S3 Sync makes calls to AWS to perform [S3 sync actions](https://docs.aws.amazon.com/cli/latest/reference/s3/sync.html).

### Do you collect any data on me, or what I am uploading?
**Never.** Frankly, we don't care what you're uploading into Amazon S3. Our policy is that your data is _your data_. See our [privacy policy](https://privacy.tornados3.com) for more information.

# Common Issues
Below are some common issues users may experience while using Tornado S3 Sync:

### My files are not syncing!
If you find that your files are not syncing, please verify the following:
* Verify your IAM User / Role has the correct permissions to put objects into your selected S3 bucket
* Verify your `S3 Bucket Region` matches the region of your selected `S3 Bucket`
* Verify you have entered the correct `Bucket Path`
* Verify you have selected the correct `Sync Directory`
* Verify you have saved your settings via the `Save Settings` button in the Settings menu
* Verify you have clicked `Sync Now` after saving your settings

### I keep having to select my local directory! 
If you have recently restarted the Tornado S3 Sync application, this is expected behavior. Unfortunately, due to the nature of MacOS' filesystem, we are unable to persist Tornado S3's access to your selected directory on application restarts. 

Fortunately, however, once you have set your local path, as long as you do not close out of Tornado S3 Sync, you will not have to select your directory upon subsequent syncs!