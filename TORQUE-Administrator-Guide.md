http://docs.adaptivecomputing.com/torque/4-2-7/torqueAdminGuide-4.2.7.pdf#%5B%7B%22num%22%3A132%2C%22gen%22%3A0%7D%2C%7B%22name%22%3A%22XYZ%22%7D%2C83.25%2C243%2C0%5D

For Blocked job, run `checkjob -v <jobid>` to check the reason,

possible reason:
state: The node is busy, can not take any additional job
CPU: the processor number is not enough to reach the requirement.
reservation time: The wall time do not match the available time.