## Running from Terminal

git4jamfpro was designed to be ran from a CI/CD platform in an automated fashion. However, you can run the git4jamfpro.sh script in Terminal as well with exactly the same results (just less magic).

When you clone the git4jamfpro repository down, the first thing you'd likely do is [download the scripts and Extension Attributes](https://github.com/alectrona/git4jamfpro/wiki/Download-Scripts-and-EAs) from your template Jamf Pro server. This will populate the "scripts" and "extension_attributes" directories in your local git4jamfpro repository. You can also test with the included sample scripts and Extension Attributes.

At this point you'd probably add/commit/push those changes to your forked git4jamfpro repository in source control so you have a replica of the scripts and extension attributes from your template Jamf Pro server in your source control.

## Pushing a Changed Script to Jamf Pro

So you want to make a change to a script and push that script to Jamf Pro? Cool, lets do that.

1. Modify the script in your local git4jamfpro repository.
2. Push that changed script to your source control:

```
# Inspect the changes
git status
```

```
# Stage the changed files
git add .

# OR stage a specific file

git add /path/to/git4jamfpro/scripts/Awesome\ Script/script.sh
```

```
# Commit the changes
git commit -m "Changed Awesome Script"
```

```
# Push the changes to your source control
git push
```

3. Now you can run git4jamfpro.sh to push that change to Jamf Pro:

```
./git4jamfpro.sh --url <JAMF_PRO_URL> --username <API_USER> --password <API_PASS> --push-changes-to-jamf-pro --backup-updated
```

## Dry Run
You can optionally add the `--dry-run` flag to simulate the process and see what could have been. 😛
