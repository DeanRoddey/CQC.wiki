CQC is based on our CIDLib C++ development system. So you just have already installed and built that. See the ReadMe for more information. Once CIDLib is present, then building CQC is fairly easy and very similar to CIDLib, though without the bootstrapping issues. The overall requirements are the same as well of course.

## Environment

As with CIDLib, we open a console window and run a script to set up the environment. Also, as with CIDLib, the easiest way to do this is to set up a short cut that you can just click to invoke. 

_We assume here that you have set up the two repositories in sibling directories as suggested in the ReadMe because the provided setup scripts both use the same CID_DEVTREE environment variable to point to the shared root directory of the two repositories_.

## Windows Platform

None of CQC is currently available for Linux development. If CIDLib's Linux support is brought up to speed this will change, but for now it's Windows only. For Windows you will invoke the batch file similarly to CIDLib, except that we'll have to add the path to where the CIDLib content is. We know it's a sibling directory but we don't enforce the name of those two directories.

So something like this, continuing with the example in the readme:

`%SystemRoot%\system32\cmd.exe /k %CID_DEVTREE%\CQC_Dev\Source\Cmd\Win32\SetCQCEnv.Cmd D: \Development\CQSL\CQC_Dev Dev \Development\CQSL\CID_Dev WIN32_WIN7`

So this runs the setup batch file for CQC and passes it:

* The drive where the repos are placed.
* The Path (to the CQC repo, no drive)
* The build mode (either Dev or Prod for debug or production)
* The path to the CIDLib directory (no drive)
* The target platform, Currently the only one is Windows 7 in Win32 mode, which is WIN32_WIN7

As with CIDLib, you invoke this short cut and it will open a command window with all of the environmental stuff set up. To do a quick test, type "ccd root" which should take you to the root of the CQC repo. Type "cidbuild" to try to run the CIDBuild utility (from CIDLib) which should display a usage banner. And of course test the cl.exe, link.exe stuff to make sure that the Visual C++ environment is correct.

## Building CQC

Once you have have the environment set up. Then you need to do an includes dependency pass, which is done the same as with CIDLib:

`CIDBuild /action=makedeps`

Since we gave no target project, that will recursively scan the entire repository and build dependencies for all of the cpp files. Since it's a full on scan it may take a few minutes.

Once that completes, just do a from the top build by just invoking CIDBuild (building is the default action if none is given.)

`CIDBuild`

That should build the entire system. If any issues occur, bring it up on the forums.

## Running Development Mode

Normally CQC is a client/server system in which the back end runs under a service. But this would be immensely tedious in development mode, and make turnarounds for testing brutally slow. So, in development mode you can just run the servers directory, and they will run as console applications. When want to shut them down, just bring up each of the, and hit Ctrl-X and they will stop. Typically you'd want to do them in reverse order of dependency, which is a matter for later documentation.

Make sure you have created the CQCData directory (under the repository root file, as discussed in the read me.) This of course normally is under the CQC directory in a real installed system, but we need one for development.

There are a few batch files for starting up the servers. To start out, do something simple like:

`startservers devices`

That will start up the three fundamental servers (Name, Log, and Configuration), then it will start up the CQC Data Server, and then it will start CQCServer, which is the driver host. You should see console windows show up for each of them.

At that point, you should be able to run CQCAdmin:

`CQCAdmin`

And you are now in a working development system. You can't do events or logic server fields and other things since we didn't start those servers. If you want to start them all up, then stop the ones we started above and just run:

`startservers`

And they will all start. Usually, for development, you don't start any more than you need, since it's tedious to stop a bunch of them every time you want to make a change and test it. See the StartServers.cmd file (in the Source\Cmd\Win32 directory) which takes various parameters to start up combinations of servers.

