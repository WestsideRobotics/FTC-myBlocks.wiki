This wiki page shows examples of custom FTC 'myBlocks' made with Liz Looney's [PR #1859](https://github.com/FIRST-Tech-Challenge/ftc_sdk/pull/1859).

After some Notes, the [second section](https://github.com/WestsideRobotics/FTC-myBlocks/wiki#simple-examples) below shows simple example myBlocks with functionality that could be accomplished with a Function using existing Blocks.  For that reason a team would likely **not** use these samples, instead staying with regular Blocks Functions that can easily be viewed and edited by all team members.

The [third section](https://github.com/WestsideRobotics/FTC-myBlocks/wiki#real-example-1---skystone-field-navigation-with-vuforia) starts with a more complex example myBlock that **expands** the capability of standard Blocks.

# Notes

A. The standalone methods (myBlocks) are housed in a single Java class created with OnBot Java, with 1/10 build time vs. Android Studio.  See Code tab above.

B. The myBlocks shown below are all tested and working fine (Moto G 2nd Gen, REV Expansion Hub).

C. Is it possible to pre-program an in-Block comment (blue question mark icon), to serve as parameter instructions and other user documentation?

D. Regarding regular parameters, the purple body of a myBlock now displays their **type**, but not their **name**.  Can the name be displayed, and the type stated or indicated?  It would be picked up from the method signature.  This would help the user understand how to use the myBlock, along with any documentation that might be supplied through the question-mark icon or other means.  Perhaps an available tooltip for each socket?  Here's a sample mock-up with a color scheme consistent with existing Blocks:

<p align="center">[[/images/0006-omniBlock.png|omniBlock mock-up]]<p>

E. Liz later added 4 special parameter types: OpMode, LinearOpMode, Telemetry and HardwareMap.  The current version (12-20-19 commit) provides/allows at least <u>3 ways</u> to access these special types.  All are tested, seem to be equivalent but perhaps there would be differences in real/complex team packages.

1. As described in the README, state each parameter **in the method signature**.  In the worst case, this makes 4 sockets on the myBlock, or 6 sockets if gamepad1 and gamepad2 are added.  That's a physically large block, with pre-filled sockets that seem (to the user) to have no purpose.  See largeBlock example below.

2. Declare the parameters (not OpMode and LinearOpMode) **outside** the method, assign them inside the method.  This reduces the myBlock to 1 socket.
<p align="center">[[/images/0003-smallerBlock-header.png|smaller Block]]

3. Bring everything **inside** the method.  Still just 1 socket.  See smallBlock example below.
<p align="center">[[/images/0004-smallBlock-header.png|small Block]]<p>

Is it possible to just give every myBlock all 6 of these parameters, without needing sockets or user instantiations?  Blocks programmers basically expect these to be available anyway.  What are the trade-offs (and goals)?

F. Similarly, hardware mapping must be itemized Java-style, inside each method that uses a device.  Can this be included?  See wiggleServo example below.

G. Side note re. editing: If a method's interface **was** changed in OBJ, must 'Build Everything', then close and re-open Blocks, replace the changed myBlock.  Otherwise (method interface **not** changed) OK to just re-run (INIT) the OpMode from the DS phone, even if not opened or saved in Blocks; allows super fast testing of minor edits.

H. Internal team impact: that 'solo' Java learner can support 'majority' Blocks students; all now contributing.  No sulker or left-outs.

I. Program-wide impact: Experienced teams can help new teams in a more direct way, beyond "sharing" a link to their Java library.

J. The FTC community might ultimately benefit from a curated repo (Blocks Store) for tested, well documented myBlocks.

<p><i>Testing corrections and comments to westsiderobotics@verizon.net</i><p>

# Simple Examples

<p align="center">[[/images/0010-Hello-World.png|Hello World]]<p>

***
<p align="center">[[/images/0020-inchesToCounts.png|Inches to Counts]]<p>
<p align="center">[[/images/0022-inchesToCounts-setPosition.png|Inches to Counts - setPosition]]<p>

***
<p align="center">[[/images/0030-sayLocation.png|say Location]]<p>

***
<p align="center">[[/images/0040-wiggleServo-loop.png|wiggle Servo - loop]]<p>

***
<p align="center">[[/images/0045-displayRuntime-loop.png|display Runtime - loop]]<p>

***
<p align="center">[[/images/0050-gamepadTest-loop.png|Gamepad test - loop]]<p>

***
<p align="center">[[/images/0060-largeBlock.png|large Block]]<p>

***
<p align="center">[[/images/0070-smallBlock.png|small Block]]<p>

***
<p align="center">[[/images/0080-stopwatchB-loop.png|stopwatch B - loop]]<p>

***

Update: as of Jan. 29, 2020 myBlocks have new optional features: a custom **comment balloon**, a custom **tooltip**, and custom **parameter labels**.  See [below](https://github.com/WestsideRobotics/FTC-myBlocks/wiki#real-example-2b---robot-battery-voltage-with-parameters) for more details.

<p align="center">[[/images/0012-BlockWithBenefits_v01.png|myBlock with new features]]<p>

Obviously the two tooltips don't both appear at the same time; each appears with a mouseover. The myBlock tooltip (at left) is custom, the socket tooltip (at right) is auto-generated based on parameter type.

# Real Example #1 - Skystone Field Navigation with Vuforia

Besides the popular task of locating the Skystone, a broader use of Vuforia is to navigate all over the game field using the 8 perimeter images and 4 Skybridge images.  The FTC sample Op Modes for webcam contain a small bug: **headings originate along the -Y axis instead of +X**.  This deviates from the standard [FTC axis system](https://github.com/FIRST-Tech-Challenge/SkyStone/wiki/Vuforia-for-Blocks#testing-the-op-mode) and the regular (RC camera) Vuforia sample Op Modes. The difference exists for the Java <u>and</u> Blocks versions of the sample Op Modes.

In November 2019 this was reported in an [FTC Forum post](https://ftcforum.firstinspires.org/forum/first-tech-challenge-community-forum-this-is-an-open-forum/teams-helping-teams-programming/76847-question-on-vuforia-navigation), and submitted as an [FTC SDK issue](https://github.com/FIRST-Tech-Challenge/ftc_sdk/issues/1836).

Part of a Java-only solution was later [posted to that Forum thread](https://ftcforum.firstinspires.org/forum/first-tech-challenge-community-forum-this-is-an-open-forum/teams-helping-teams-programming/76847-question-on-vuforia-navigation#post77229).  The posted section of code uses a significantly different transformation method that avoids using a certain (suspected faulty) matrix. That Java code **could not be converted into Blocks**; several key Vuforia-related elements simply didn't exist in Blocks.  I chose this as a "real" exercise to implement the new myBlocks.  Namely, to create a myBlock of the FTC sample Op Mode for webcam, edited with the posted solution to correct the heading error.

I got it running first in Android Studio.  The combined Java code is [posted here](https://github.com/WestsideRobotics/FTC-myBlocks/blob/master/myVuforiaNavWebcamAS_v02.java); simply add that file to the TeamCode folder, insert a Vuforia key, and build the APK.  The myBlock itself doesn't look very exciting:

<p align="center">[[/images/0100-webcamNav-v02.png|webcam navigation]]<p>

When placed in the INIT section of a blank Op Mode, this myBlock initializes Vuforia, enables the Camera Stream, and provides telemetry of the robot's location on the FTC game field (when a target image is visible).  The Z-angle headings correctly originate along the +X axis.

Note: teams wouldn't bother to develop this particular Block, since there's an [easy workaround](https://ftcforum.firstinspires.org/forum/first-tech-challenge-community-forum-this-is-an-open-forum/teams-helping-teams-programming/76847-question-on-vuforia-navigation?p=81343#post81343).  But this exercise demonstrated the potential of FTC myBlocks, to do tasks previously not available with standard Blocks.

1-26-2020 update: Simply copying the Android Studio code into OnBot Java, the Op Mode built cleanly and ran correctly.  No edits needed, except of course the class name to match the Op Mode.  So, providing any team with that Java code as a text file, along with the RC APK, would allow them to enter their Vuforia key, 'Build Everything', and immediately have a working myBlock with correct webcam navigation.

# Real Example #2a - Robot Battery Voltage

This myBlock was inspired by a discussion on accessing robot [battery voltage](https://github.com/FIRST-Tech-Challenge/SkyStone/issues/6), not currently available with standard Blocks.  Thanks to @vwestin and @AlecHub.

<p align="center">[[/images/0150-batteryVoltage.png|battery voltage]]<p>

Unlike the previous Example #1, the Java code ([posted here](https://github.com/WestsideRobotics/FTC-myBlocks/blob/master/MyBlock_batteryVoltage_v03_OBJ.java)) of this myBlock was originated and tested entirely in OnBot Java.  Android Studio was not needed for a first draft.

# Real Example #2b - Robot Battery Voltage, with parameters

As of Jan. 29 2020, myBlocks now have valuable optional features: a custom **comment balloon**, a custom **tooltip**, and custom **parameter labels**.  This Example #2b re-works the above getVoltage() method with streamlined code and a demonstration of the new features.

<p align="center">[[/images/0160-batteryVoltage_v4.png|battery voltage v4]]<p>

Creation of a myBlock is now done with the annotation **@ExportToBlocks** immediately preceding the method.  The optional new features may be listed in parentheses as shown above.

For myBlock publication, the **Java class** name can be short and generic such as MyBlocks or Utilities.  It would contain many or all myBlocks to be available in an Op Mode, not just one myBlock per this Example #2b.  That class must be public and static, must not be abstract, and must be in a class in the org.firstinspires.ftc.teamcode package.

As shown above, the myBlocks Java class can extend a convenient new class called **BlocksOpModeCompanion**.  Do this if any of the Java methods will use these objects: opMode, linearOpMode, hardwareMap, telemetry, gamepad1, or gamepad2.  (They probably will!)  Otherwise they can be declared manually in each method, as shown above in [Simple Examples](https://github.com/WestsideRobotics/FTC-myBlocks/wiki#simple-examples).

After editing (and "Build") in Java, the using Op Mode must usually be **re-opened** from the Blocks menu.  Replace the old myBlock with the edited version.  Minor internal edits don't all require this, but it's a good habit.

In this Example #2b the parameters are not functional.  They simply demonstrate the range of types (numeric, text and Boolean), and the ability to display a **parameter label** that's different than the actual parameter name in the method's signature.

Obviously the four **tooltips** don't all appear at the same time; each appears with a mouseover. The myBlock tooltip (at lower left) is custom, the socket tooltips (at right) are auto-generated based on parameter type.  If a custom tooltip is not specified, the default tooltip will name the method, its enclosing class, and return type.

Other notes on annotations:
* The optional annotation features may appear in **any order**, separated by commas.
* A comment and tooltip must each be entered on a **single line**, no line breaks.  The long comment text shown above is 'rolled over' only for display here.
* The comment text **can be edited** in the Blocks Op Mode.
* The blue question-mark Comment icon will appear only if a custom comment is specified.  Can be added/removed by the Blocks user.
* As shown above, the syntax for multiple parameters is: parameterLabels = {"labelOne", "labelTwo"}.  Line breaks may be used between labels.  For a **single** parameter, this also works: parameterLabels = "sampleParameter".
* Parameter labels do **not** need to match the actual parameter names.
* If the **number** of parameter labels does not match the actual number of parameters, **all** custom label(s) will be ignored. Instead the myBlock will show the default label, the **parameter type**.
* Maximum of 21 myBlock parameters (!).

As with the previous Example #2a, this myBlock's Java code ([posted here](https://github.com/WestsideRobotics/FTC-myBlocks/blob/master/MyBlock_batteryVoltage_v04_OBJ.java)) was developed entirely in OnBot Java.  This is encouraging for FTC robotics programs not using Android Studio, for reasons including school computers that prevent software installation.

***
# Example #3: saySomething

This (silly) example, in several versions, was used for testing various **Java types** for myBlock parameters and returned values.  All worked fine.  If a robot operator presses the A or B gamepad button as specified by the myBlock parameters, the DS phone gives an audio prompt.

<p align="center">[[/images/0200-saySomething_v07.png|saySomething v07]]<p>

Its Java code is [posted here](https://github.com/WestsideRobotics/FTC-myBlocks/blob/master/MyBlocks_v07_testing.java).  Had a sharp reminder of Java 101: unlike primitive types, Strings must be compared with **Object.equals()** rather than **==**.

Using **sleep()** is slightly discouraged but popular with new programmers coming from Blocks.  The posted code reflects a poor effort to call sleep() in a myBlock; the mistake was using the class name LinearOpMode instead of the automatically passed object name linearOpMode.  Got it working but not simply.  Anyway it's better to use [timers](https://github.com/WestsideRobotics/FTC-Timers/wiki).  In this example myBlock, sleep() was used to make the audio prompt uninterruptible (for 1 of the 4 options).  A later test version v09 gets it right, with simple calls to linearOpMode.sleep().

_Note: could telemetry.speak have a myBlock equivalent of AndroidTextToSpeech.isSpeaking()?_

**2/5/20 update:** all works in **Android Studio**.  Copied the v07 Java code from OnBot Java directly into Android Studio; compiled and installed fine, the myBlock works the same.  Also made a [v08 standalone](https://github.com/WestsideRobotics/FTC-myBlocks/blob/master/MyBlocks_v08_testing_standalone.java) (void) myBlock that **calls a non-myBlock method** in the same class; works fine.

***
# Example #4a: wiggleServo

This myBlock tests **linearOpMode** and **hardwareMap**, namely how to access configured motors, servos, sensors, etc.  Previous example myBlocks had tested telemetry and gamepads.  

<p align="center">[[/images/0210-wiggleServo_v09.png|wiggleServo v09]]<p>

In this simple example ([v09 code is here](https://github.com/WestsideRobotics/FTC-myBlocks/blob/master/MyBlocks_v09_hardwareMap_OBJ.java)), using hardwareMap requires the Java student developer to already know the **name** of the device in the configuration file.  Conversely, the myBlock could tell the end user what name must be used in the config file.  Perhaps the end user could specify the device name as a myBlock parameter -- will try this next.

This v09 example also correctly uses **linearOpMode.sleep()**.

Note: This myBlock does **not** accomplish anything that couldn't be done with regular Blocks.  It's an open question whether myBlocks will also be used as a 'tidy' replacement for Functions.

***
# Example #4b: Wiggle a **specified** Servo

For this myBlock, the Blocks end-user **specifies which Servo** to operate. Unlike the previous Example #4a, this myBlock Java method does **not** have the device name hard-coded.

<p align="center">[[/images/0220-wiggleServo_v10.png|wiggleServo v10]]<p>

The device name must match the configuration file.  Not quite as convenient as a drop-down list, but the name is easily retyped from any other drop-down list in the same Blocks session.  No need to consult the DS phone's config menu.

The Java code for this ([v10 posted here](https://github.com/WestsideRobotics/FTC-myBlocks/blob/master/MyBlocks_v10_hardwareMap_OBJ.java)) was super easy.  The hardwareMap declaration was moved inside the method, to receive the device name as a String parameter.  No manipulation of the String was needed.

This feature may lead to a family of separate myBlocks to interact with 1 device, 2 devices, etc.  A generic alternate could be a single myBlock to interact with, say, up to 4 DC motors.  The Java method would process only those DC motors with a filled-in parameter name.

***

# Example #5: Read/Write File Access

The current version of regular Blocks does not provide **read/write access to an external file**, other than writing entries to the Log file.  File access has been a useful capability available only to Java programmers.  Now it can be done with myBlocks.

This myBlock **writes** a numeric value to a specified filename.

<p align="center">[[/images/0300-writeToFile_v02.png|writeToFile v02]]<p>

This companion myBlock can later **read** that value from the same file.

<p align="center">[[/images/0310-readFromFile_v02.png|readFromFile v02]]<p>

These simple examples ([Java code here](https://github.com/WestsideRobotics/FTC-myBlocks/blob/master/MyBlocks_fileAccess_v02_OBJ.java)) support only a single value per filename.  Better versions would allow multiple values and data types.

The file and its data exist apart from the FTC apps and Op Modes.  Write and read actions can happen in **different Op Modes** (tested successfully), allowing Autonomous to pass information to TeleOp.

Another example: a special **set-up Op Mode** could allow gamepad input to choose an autonomous strategy and adjust key parameters.  The robot could then be idle for a long time, even turned off.  When the match begins, the Autonomous Op Mode would read those settings and implement the chosen/adjusted actions.

Also: a **dedicated log file** could report key sensor data in a custom format, with optional time-stamps.  For program development and debugging, this could be more efficient than working with the large standard logs.

***

Ideas for other useful myBlocks:

1. Set one or more program variables from the gamepad.  This can be done with regular Blocks, but a good user interface would require multiple long and complex Functions.

2. Driving actions with multiple sensor controls.  For example, gyro-based steering towards a distance goal (ultrasonic or vision target).  Or Run_To_Position while following a line.  A myBlock can provide Blocks users with controls previously considered too complex.

3. Providing access to third-party libraries such as FTCLib, Road Runner, EasyOpenCV, OpenFTC, [DogeCV](https://github.com/FIRST-Tech-Challenge/ftc_sdk/pull/1859#issue-347292442) and many others.

4. Control the LED flashlight on the RC phone.

<p>
.

Notes added 4-25-20, from Liz Looney:

I have a few suggestions to reduce the overhead.

Limit the number of parameters. If you have a method that needs something and that something doesn't change, consider having a initialize method that you call once at the start of the opmode. The initialize method can store stuff so you don't have to pass it over and over later on.

Limit the number of calls. Calling a single method that does 5 things has less overhead than calling 5 methods that each do one thing.
<p>
.

<p>

<p><i>Testing corrections and comments to westsiderobotics@verizon.net</i><p>

