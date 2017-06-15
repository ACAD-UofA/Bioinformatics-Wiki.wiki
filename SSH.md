SSH is a protocol for logging into remote systems and is used exclusively for access to ACAD servers. If you are on a Mac, you already have SSH installed and can access it from a Terminal. For windows users, please install [[PuTTY|https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html]].

# Logging in for the first time (from a Mac or Linux)
Open a Terminal. You will see a prompt in the terminal, likely containing your username and workstation name, followed by a dollar symbol ($). Using the `ssh` command, specify your university username and the hostname of the target server. See the example session below, where input typed by the user is in **bold** type.

`grg@IonTorrent:~$ **ssh a1158147@acad2.rc.adelaide.edu.au**
*****************************************************************************`
	************************The University Of Adelaide***************************
	*******************************SECURED LOGIN*********************************
	*****************************************************************************


	Use of this system is restricted to authorised users only. 


	Without such permission, your access is UNAUTHORISED and you are committing 
	a criminal offence under Australian law.

	Under the Federal Cybercrime Act 2001 (Cth), Schedule 1, Part 10.7 - 
	Computer Offences, Division 477 (as amended) it is an offence to:

		(i) Obtain unauthorised access to data held in a computer; or

	       (ii) Cause unauthorised modification of data held in a computer; or

	      (iii) Cause unauthorised impairment of electronic communications
		    to or from a computer

	These offences are punishable by imprisonment for life or a period of 5 or
	more years.

	The University of Adelaide logs all activities and login attempts on this 
	equipment, including but not exclusively the IP address and keystrokes that
	are made on this console.

	The University of Adelaide will liaise with law enforcement officials to 
	prosecute any individuals that unlawfully access this system.


	*****************************************************************************
	*****************************************************************************


	a2158147@acad2.rc.adelaide.edu.au's password: **PASSWORD**
	
	Last login: Never logged on
	Kickstarted on 2015-02-12
	[a1158147@acad2 ~]$ 




# Setting up SSH keys


# Setting up your SSH config file