# Readme File Research

## 1. Objective

Design a reactive navigation algorithm for an autonomous racing robot that uses a 2D LiDAR to navigate an unknown closed track without colliding with the boundary walls. The robot should target 5 m/s when safe, slow down for corners and narrow passages, and complete consecutive laps without human intervention.

## 2. Requirements and constraints

The track contains straight sections, smooth and sharp turns, and varying widths. Its boundary walls are the only obstacles. no map or global goal coordinates are available.

| Constraint |  |
| --- | --- |
| No SLAM |  |
| No Nav2 |  |
| No predefined map or waypoints |  |
| No GPS or ground-truth position |  |
| Real-time sensor decisions |  |
| Different layouts |  |

## 3. Research questions

### 1. How can a robot distinguish between occupied and free space using LiDAR?

The 2D LiDAR measures distance to a detected surface in a series of directions. For a valid first return, the ray before the detected surface is considered observed free space, the endpoint represents a detected obstacle, and we consider space behind the endpoint unknown. Space between rays is not guaranteed to be free. Invalid readings are treated as unknown; a documented no-return reading may indicate free space up to the sensor's usable range, not beyond it.

For measurement index `i`, the bearing is `theta_i = angle_min + i * angle_increment`. A valid distance `r_i` gives a point in the sensor frame:

- `x_i = r_i * cos(theta_i)`
- `y_i = r_i * sin(theta_i)`

Here the forward direction is positive x and the left direction is positive y, after considering the sensor mounting orientation. This gives the controller local geometric information about the walls without building a global map.

### 2. How can the robot determine which direction is safest to travel?

It should compare groups of adjacent LiDAR rays (Group of measurments) rather than individual measurements. Follow-the-Gap identifies contiguous open angular regions, accounts for nearby obstacles and selects a local target in a suitable region. The proposed extension checks whether the robot can actually follow a path toward each candidate without its body intersecting a wall or entering unobserved space. Among feasible candidates, prefer useful forward progress, good wall clearance and smooth steering.

### 3. Is driving toward the farthest detected point always a safe decision?

No. The longest ray might pass through a narrow opening that the robot cannot fit through, or run close to a wall. A direction that looks open from the LiDAR can also require a turn sharper than the robot can perform. A safe decision must consider clearance, body dimensions, turning limits and stopping distance. For example, a 0.40 m wide robot cannot enter a 0.35 m opening even if a laser ray travels through it for several metres.

### 4. How can the robot consider its own physical width when navigating?

Let assume `W` is the robot width and `m` the desired safety margin on each side. The minimum width of a straight opening is `W_required = W + 2*m`. For example, with an illustrative width of 0.40 m and margin of 0.10 m per side, the required width is 0.60 m. These are example values, not dimensions supplied in the assignment.

A safety buffer around detected obstacles prevents the gap finder from selecting directions that are too close to a wall. The effective lateral buffer is `W/2 + m`. This is only a preliminary filter: during a turn the robot's front and rear may sweep outside the path of its centre. The complete rectangular footprint (length and width, including the margin) must therefore be checked along candidate trajectories. Unknown space is not treated as safe clearance.

### 5. How should the robot adjust its velocity when approaching a sharp turn?

It should slow down before the turn rather than wait until the wall is close. A tight turn requires greater lateral acceleration at a given speed. The available stopping distance also decreases as the visible corridor shortens. The controller limits its speed using the estimated path curvature and the distance over which the entire robot can safely travel and stop. It accelerates gradually toward 5 m/s only when the selected path has adequate clearance and sight distance. Section 6 explains the proposed equations.

### 6. How can the robot navigate an unknown environment without building a map?

Reactive navigation uses the current scan to select a temporary driving direction relative to the robot. After the robot moves, a new scan replaces the old scan and a new target is calculated. The walls guide the robot around the closed circuit. No global position, stored map or predefined waypoint is required. A small amount of previous command state can discourage steering oscillations; it is not a map. The approach is local, so it cannot guarantee recovery from every possible starting orientation or every track geometry. 

### 7. How does the robot continuously update its decisions while moving?

A ROS 2 subscriber receives each new LiDAR scan. The controller validates the scan, finds candidate gaps, checks clearance, selects a direction, calculates steering and safe speed, and publishes a drive command. The cycle repeats automatically. A separate timeout watchdog requests a stop if fresh valid scans or control updates cease. At 5 m/s, a 10 Hz scan rate corresponds to 0.50 m of travel between scans; 20 Hz corresponds to 0.25 m. Scan acquisition, processing and actuation delays must be considered when deciding whether high speed is safe.

## 4. Algorithm selection

| Approach | Main idea | Advantages | Limitations |
| --- | --- | --- | --- |
| Wall following | Maintain a desired distance from one wall. | Simple, no global map needed. | May behave poorly at sharp corners or changing widths. |
| Follow-the-Gap (FTG) | Find open angular regions in a LiDAR scan. | Simple, reactive, suitable for racing tracks. | Basic versions may ignore body sweep, braking distance and steering limits. |
| Artificial potential fields | Combine attraction toward a desired direction with repulsion from obstacles. | Can work with local sensor data. | Can oscillate or become trapped in local minima. |

**Selected approach: Enhanced Follow-the-Gap.** FTG is the basis. The proposed additions are footprint-aware gap filtering, feasible trajectory checks and adaptive speed control. These additions are design choices for this assignment, not claims about the original FTG method.

## 5. Decision-making process

![Decision-making flowchart](flowchart.png)

1. Receive a fresh LiDAR scan and validate timestamps, angles and ranges. Stop if sensor information is insufficient or stale.
2. Transform valid measurements into the robot frame using the fixed sensor mounting geometry. Identify observed free rays, wall returns and unknown regions. Restrict candidate directions to a suitable forward field of view, while retaining side measurements for footprint checks.
3. Apply an obstacle safety buffer and identify consecutive directions with adequate free depth. Preserve short-range returns rather than smoothing away nearby walls.
4. Sample targets in the interior of candidate gaps. Generate feasible steering paths from these local targets using the robot's turning model and steering limits.
5. Reject candidate paths whose swept, margin-expanded footprint intersects a detected wall or enters unobserved space. Check each path up to its proposed stopping horizon, including the effects of steering transitions. Reject gaps that cannot accommodate the robot.
6. If no safe candidate remains, request a controlled stop and reevaluate on the next scan. Otherwise select a candidate with good forward progress, sufficient clearance and stable steering. For example, rank normalized forward progress and clearance positively, and penalize steering changes; safety is a hard constraint before ranking.
7. Calculate a safe speed using curvature, clear stopping distance, latency and the 5 m/s limit. If no positive safe speed is available, brake to a stop.
8. Publish the selected steering and speed. Limit acceleration and steering changes; emergency braking must not be delayed by smoothing. Repeat with the next scan.

## 6. Proposed mathematical model

For the steering example, assume an Ackermann-steered vehicle. The assignment does not specify the drivetrain; an actual model's interface and dimensions must be inspected before implementation.

A temporary target at `(x_t, y_t)` relative to the rear axle gives lookahead distance `L_d = sqrt(x_t^2 + y_t^2)` and heading `alpha = atan2(y_t, x_t)`. A simple geometric turning model gives:

- Path curvature: `kappa = 2 * sin(alpha) / L_d`
- Steering angle: `delta = atan(L * kappa)`

`L` is the wheelbase. Reject candidates outside the steering limit (or regenerate and recheck the limited trajectory). The current scan and fixed robot geometry supply the local target; no global path is needed.

The speed controller uses three limits:

- Target speed: `v_max = 5 m/s`.
- Curvature limit: `v_curve = sqrt(a_lat_max / max(abs(kappa), epsilon))`, where `a_lat_max` is a configured lateral acceleration limit and `epsilon` prevents division by zero.
- Stopping limit: require `v*T + v^2/(2*a_brake) <= d_clear`. Solving for speed gives `v_brake = sqrt((a_brake*T)^2 + 2*a_brake*d_clear) - a_brake*T`.

`T` is a conservative total sensing, processing and actuation delay; `a_brake` is a conservative available braking deceleration; `d_clear` is the usable collision-free distance along the checked trajectory after allowances for uncertainty. The final target is `v_target = min(v_max, v_curve, v_brake)` with gradual acceleration. Use a conservative upper bound on actual speed (e.g. a validated drive-model bound) to decide when immediate braking is necessary, rather than assuming commanded speed equals actual speed.

Example: with an assumed safe lateral acceleration of 2 m/s², a 2 m radius curve gives curvature 0.5 m⁻¹ and a curvature speed limit of 2 m/s. The numbers are illustrative; the real parameters must be measured in simulation. The formula does not guarantee safe operation if sensor coverage, traction or braking assumptions fail.

## 7. Pseudocode

```text
initialize robot dimensions, sensor geometry, and controller parameters
initialize previous command to STOP
start independent watchdog: brake if scans or commands become stale

on each new LiDAR scan:
    if scan is stale, invalid, or insufficient:
        publish STOP / brake
        return

    observed_space = interpret_scan_in_robot_frame(scan)
    gaps = find_open_gaps(observed_space, obstacle_buffer)
    candidates = generate_local_steering_paths(gaps, turning_limits)
    safe_candidates = []

    for path in candidates:
        clearance, clear_distance = check_swept_footprint(path, observed_space)
        if path is feasible and safe stopping is possible:
            safe_candidates.append(path, clearance, clear_distance)

    if safe_candidates is empty:
        publish STOP / brake
        return

    best_path = rank_by_progress_clearance_and_smoothness(safe_candidates)
    steering = calculate_feasible_steering(best_path)
    speed = min(5, curvature_speed_limit(best_path), braking_speed_limit(best_path))

    if safe motion is not possible or emergency braking is needed:
        publish STOP / brake
    else:
        publish validated steering and speed with acceleration limits

    update previous command
```


## 8. Proposed validation and limitations

The following tests would be performed after implementation; no results are claimed yet.

| Test | Expected behaviour |
| --- | --- |
| Straight section | Accelerate toward 5 m/s where clearance and stopping distance permit. |
| Sharp and smooth turns | Reduce speed in advance and steer without wall contact. |
| Narrow and varying-width sections | Reject insufficient gaps and maintain body clearance. |
| Different starting positions and track layouts | Use the same controller rules without a predefined route. |
| Missing or stale LiDAR data | Request braking rather than continue blindly. |
| Consecutive laps | Suggested acceptance test: five collision-free laps on each of at least two distinct tracks. |

Performance metrics would include collisions, completed laps, minimum body-to-wall clearance, average and peak speed, and emergency stops. Simulation-only measurements may be used for evaluation, never as inputs to navigation. The target of 5 m/s is conditional on safe operation. Track width, turning radius, friction, sensor coverage and latency determine whether that speed is physically achievable. Local reactive methods may stop in ambiguous situations and cannot guarantee completion for arbitrary infeasible initial orientations or geometries.

## 9. Conclusion

Enhanced Follow-the-Gap combines real-time LiDAR processing, physical-width awareness, local steering feasibility and speed adaptation. It is designed to satisfy the mapless navigation constraints while providing a clear implementation plan for future ROS 2 and Gazebo work. Actual performance must be established through testing.

## 10. References

1. F1TENTH educational course, [Lab 4 – Follow the Gap](https://f1tenth-coursekit.readthedocs.io/en/stable/assignments/labs/lab4.html). Baseline reactive navigation and gap selection.
2. ROS 2 common interfaces, [LaserScan message definition](https://github.com/ros2/common_interfaces/blob/rolling/sensor_msgs/msg/LaserScan.msg). Scan fields and coordinate conventions.
3. Course assignment file, Sections 1–7. Project requirements and deliverables.
