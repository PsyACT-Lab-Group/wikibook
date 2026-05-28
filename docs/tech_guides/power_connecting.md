---
authors:
  - anna_ext
---
# Connecting to Power

Power is TAU's Linux cluster. Before using it, make sure your university account has the right group permissions and that you can connect through the university network.

## Request access

Let the lab's technical support manager (Hiddai as of writing this) know you want access. He will mail the helpdesk with the PI's approval to create a user for you.

## Connect to the university network

After your user is added, make sure you have access to the university network. Being connected to Free-TAU is not enough.

- LAN connection: this is usually the best option. On Macintosh computers, reach out to [aharons@tauex.tau.ac.il](mailto:aharons@tauex.tau.ac.il). You may need to install software and provide your MAC address, which you can find with `ifconfig`.
- Wi-Fi connection: connect through the university VPN. TAU has a Hebrew VPN guide [here](https://computing.tau.ac.il/helpdesk/remote-access/communication/vpn).

Set the VPN before connecting to Power.

Note - LAN connections with laptops is prohibited for some reason in the university, so it won't work.

## Log in

Use Command Prompt, PowerShell, Terminal, iTerm, or another SSH client:

```bash
ssh USER@slurmlogin.tau.ac.il
```

Replace `USER` with your university username. The password is your university password.

```{note}
Power is a Linux cluster, so it helps to be familiar with basic Linux command-line syntax. Ubuntu's [command-line tutorial](https://ubuntu.com/tutorials/command-line-for-beginners#1-overview) is a good starting point.
```

```{warning}
Do not run simulations directly on the login node. Jobs should be submitted through the Slurm queue with `sbatch`. See [](power_running.md) for the lab guide, or TAU's [Slurm job submission guide](https://hpcguide.tau.ac.il/index.php?title=Submitting_a_job_to_a_slurm_queue).
```