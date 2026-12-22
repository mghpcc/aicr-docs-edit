# Idle GPU Jobs

AICR automatically watches GPU jobs on the B200 and RTX partitions. If a job holds GPUs without using them, you get a warning email, and if the GPUs stay idle the job is cancelled so the GPUs can go to someone waiting in the queue.

!!! info "Rollout status"

    AICR is currently in a **notification-only period**. If one of your jobs has idle GPUs, you will receive the emails described below, but **no jobs are cancelled**. Cancellations begin on an **enforcement date that will be announced to all users in advance** (date to be announced). Use this period to fix or resize your jobs, or to talk to your Support Coordinators about your workflow.

## Why AICR does this

GPUs are scarce and expensive. A job that reserves GPUs but does not use them makes other jobs wait, even though the hardware is doing nothing. Automatic detection lets AICR apply the same rule to everyone, instead of relying on manual checks.

## What is monitored

| | |
| :-- | :-- |
| **Partitions** | `b200-batch`, `b200-fullnode`, `b200-devel`, `rtx-batch`, `rtx-devel` |
| **Jobs** | All GPU jobs in those partitions |
| **"Idle"** | A GPU at **0% utilization** |

## When a job is cancelled

| Situation | Warning | Cancellation |
| :-- | :-- | :-- |
| The job **never uses** its GPUs | After 30 minutes | After 1 hour |
| The job **used its GPUs, then they go idle** | After 30 minutes of idleness | After 1 hour of idleness |

!!! warning "One idle GPU is enough"

    A job is flagged if **any** of its allocated GPUs is idle. An 8-GPU job that keeps only 7 GPUs busy is still flagged. If your code cannot use all the GPUs you requested, request fewer.

The limits are intentionally strict at the start. AICR will review them periodically using data generated from Job Defense Shield data.

## The emails you will receive

The following messages come from a no-reply address:

- **Warning email.** Names the job and the time it will be cancelled if the GPUs stay idle.
- **Cancellation email.** Tells you the job was cancelled.

Both invite you to fix the job or contact your institution's Support Coordinator, and link back to this page.

## What to do about a warning

1. **Check the job.** Is the code running on the GPU, or did it fall back to the CPU, stall on data loading, or fail quietly?
2. **Fix or stop it.** Cancel the job (`scancel <jobid>`) if it is not doing useful GPU work, and resubmit once fixed.
3. **Request only what you use.** If one GPU is idle, resubmit with fewer GPUs.
4. **Ask for help.** Contact your institution's Support Coordinators (see [Getting Help](getting-help.md)).

### Checking GPU activity

You can look at a running job from a login node:

```bash
srun --jobid=<jobid> --overlap nvidia-smi
```

### Common causes and fixes

| Cause | What to try |
| :-- | :-- |
| Code is running on CPU | Check that your framework sees the GPU and that the code moves data and model to it |
| GPU job waits on slow data loading or setup | Prepare data first, or stage it in a CPU-only job |
| Workflow alternates GPU and CPU stages (for example inference, then evaluation) | Split the stages into separate dependent jobs (`sbatch --dependency=afterok:<jobid>`) so the GPU is only held while used |
| Job requests more GPUs than the code uses | Request fewer GPUs |
| Interactive or `-devel` session left open | End the session when you are not working and start a new one when you return |


!!! warning

    Please do not run dummy workloads to keep GPUs busy. That defeats the purpose of the policy and wastes the capacity others are waiting for.

## Exemptions

Some legitimate workflows have unavoidable idle GPU periods. If yours does, **contact your Support Coordinator**. They can discuss your workflow, help you restructure it, and, at their discretion, exempt you from automatic cancellation. 

An exemption means you have discussed your workflow with your support team, have tried to fix the job, and use GPUs responsibly. It is not blanket approval for a particular process.

!!! warning

    Do not submit a ticket to AICR directly as only Support Coordinator can request exemptions.

## Getting help

Contact your institution's support team. The [Getting Help](getting-help.md) page lists the contact for each institution and explains how to write a good request.

Because the warning and cancellation emails come from a no-reply address, replying to them will not reach anyone. When you write to your support team, include your username and institution, the Slurm job ID, and the text of the warning or cancellation email. They can help you diagnose idle jobs, resize requests, and decide whether an exemption fits.

## FAQ

**Which jobs are covered?**
All GPU jobs in the B200 and RTX partitions listed above.

**My job uses 7 of its 8 GPUs. Is it affected?**
Yes. A job with any idle GPU qualifies. Request the number of GPUs your job can use.

**A short idle gap occurred in my job. Will it be cancelled?**
Cancellation requires a full hour of idleness (or an hour with no GPU use at job start), after a warning at 30 minutes. Brief pauses will not trigger it.

**My job was cancelled. What now?**
Check why the GPUs were idle, fix or resize the job, and resubmit. If the job is legitimate as written, contact your Support Coordinator.

**Can I get an exemption?**
Yes, through your Support Coordinator. See [Exemptions](#exemptions).

**I received a warning email. Was my job cancelled?**
No. During the notification-only period, jobs are not cancelled. The email shows what would happen once enforcement starts. The cancellation time it names applies only after the announced enforcement date.

## Related pages

- [Getting Help](getting-help.md)
