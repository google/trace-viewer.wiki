# Contributing to trace-viewer

We use pull requests to merge patches into trace-viewer. If you'd like to
contribute, fork the trace-viewer repo, make your changes in a branch and
send a pull request.

## Contributing from a chromium checkout.
If you already have chromium checked out you should be able to add your fork'd repo as a remote.
After hitting the fork button, you can go into src/third_party/trace-viewer and do:

```
git remote add trace-viewer git@github.com:dj2/trace-viewer  (where dj2 becomes your github username)
```

Then, you can develop your feature in a branch and do:

```
git push trace-viewer <branch>
```

Once pushed, if you go to github.com/google/trace-viewer it should present you with a button to send a pull request to the main repo.

You will probably want to disconnect your checkout from gclient at this point so it doesn't do strange things on updating. This is done by editing the .gclient file for your chromium checkout and adding:

```
 u'custom_deps': {
      'src/third_party/trace-viewer': None,
 },
```

into the solution for chromium.

## Development
When working on trace-viewer you'll be using the dev server a lot. This is used
to both run the tests and to view the example trace files. You can run
the dev server by doing:

```
./run_dev_server.py
```

You can now run a tracing example page by going to
http://localhost:8003/examples/trace_viewer.html ... this will show any file in
the ./test_data/.

Trace viewer is heavily unit tests. You can run any of the tests by browsing to http://localhost:8003/.

## Legal
If you're new to the chromium-family of projects, you will also need to sign the
chrome contributors license agreement. You can sign the
[Contributor License Agreement](https://code.google.com/legal/individual-cla-v1.0.html),
which you can do online. It only takes a minute. If you are contributing on
behalf of a corporation, you must fill out the
[Corporate Contributor License Agreement](https://code.google.com/legal/corporate-cla-v1.0.html)
and send it to us as described on that page.

If you've never submitted code before, you must add your (or your organization's)
name and contact info to the Chromium AUTHORS file.

## Working with examples page
The  `examples/trace_viewer.html` is a standalone Web page simulating
the `about:tracing` page with canned tracing data.

If you run the `run_dev_server.py` script in the root directory
then navigate to `localhost:8003/examples/trace_viewer.html` you should be
able to see an example trace.

If you want to see other data, place your file in the test_data directory
and reload the trace_viewer.html page.  It isn't possible to capture a new trace from the
example file as `chrome://tracing` has to be built directly into chrome to
have the needed access.

## Updating Chromium's about:tracing
To get your change to appear in Chrome's about:tracing, commit to trace-viewer.
Make a note of the svn revision you landed. Then find the git revision by
rebasing third_party/trace-viewer to origin/master and finding the corresponding
git rev for your patch:

```
$ cd $CHROMIUM_SRC/third_party/trace-viewer
$ git fetch && git rebase origin/master
$ git log
...
commit 6f49169ab7d1d58a6c10e6631ebe91f191b4892b
Author: you@chromium.org
Date:   Wed Aug 20 00:00:00 2014 +0000

    Patch description
```

Then edit Chrome's [src/DEPS](http://src.chromium.org/chrome/trunk/src/DEPS)
file. Look in there for a line like:

```
  "src/third_party/trace-viewer":                                                |
      Var("chromium_git") + "/external/trace-viewer.git@6f49169ab7d1d58a6c10e6631e\|
be91f191b4892b", # from svn revision 1489
```

Update the number to the git/svn rev you want to roll to, and
[contribute a codereview to chrome](http://www.chromium.org/developers/contributing-code)
for the edit. If you are a Chromium committer, feel free to TBR this.

## Some notes

  * Testing full files against importer changes: put a file into test_data/,
then edit and run src/interactive_tests.html.
