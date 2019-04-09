## Week-1 : 10th March - 16th March 2019
- Selected Self-Tuning PIE implementation as course project topic.
- Consulted course instructor for induction.
- Understood theory behind PIE and Self-Tuning PI algorithms.

## Week-2 : 17th March - 23rd March 2019
- Consulted with Shikha Bakshi for ns-3 implementation of Self-Tuning PI.
- Created Github repository and added original PIE ns-3 implementation.
- Added STPIE functionality in Calculate_P function.
- Removed redundant variables (m_deptbytes).
- Removed 2 knobs (sampling frequency, routerbusytime).

## Week-3 : 24th March - 29th March 2019
Understood the use of the following variables: 
- _knrc_ : EWMA constant for estimation of N/RC.
- _thnrc_ : Estimated N/RC.
- _kc_ : EWMA constant for capacity estimation.
- _thc_ : Estimated capacity.
- _kp_ and _kpi_ parameters.

## Week-4 : 30th March - 5th April 2019
- Removed unused variables.
- Introduced _dept_Packets_ variable to count the number of packets dequeued.
- Trace sources added for alpha and beta.
- Proper comments added. 
