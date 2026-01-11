// ====================================
// Clip-In Side Bracket – 3" DIAMETER
// QWORK Fire Alarm
// ====================================

// ---------- PARAMETERS ----------
circle_radius = 38.1;       // 3 inch diameter
cradle_thickness = 7;
cradle_depth = 22;

alarm_body_depth = 24;      // how far bracket clips onto alarm
alarm_side_lip = 5.5;       // thickness of alarm side
clip_clearance = 0.8;

bracket_height = 70;
bracket_thickness = 6;
spring_length = 20;
spring_thickness = 3;

// ---------- MAIN ----------
union() {

    // Base Plate
    cube([bracket_thickness, alarm_body_depth, bracket_height]);

    // Top Clip
    translate([0,0,bracket_height-16])
        snap_clip();

    // Bottom Clip
    translate([0,0,6])
        snap_clip();

    // Circular Snap Cradle
    translate([
        bracket_thickness,
        alarm_body_depth + cradle_depth,
        bracket_height/2
    ])
    rotate([0,90,0])
    cradle();
}

// ---------- MODULES ----------
module snap_clip() {
    difference() {
        cube([bracket_thickness, spring_length, 14]);

        // Flex gap
        translate([-1, alarm_side_lip + clip_clearance, 0])
            cube([bracket_thickness+2, spring_length, 14]);

        // Entry ramp
        translate([-1, -1, 9])
            rotate([45,0,0])
            cube([bracket_thickness+2, 6, 6]);
    }
}

module cradle() {
    difference() {
        // Outer wall
        cylinder(
            h = cradle_thickness,
            r = circle_radius + 5,
            center = true
        );

        // Inner clearance
        cylinder(
            h = cradle_thickness + 1,
            r = circle_radius,
            center = true
        );

        // Snap opening
        translate([-circle_radius*2, -circle_radius, -circle_radius])
            cube([circle_radius*4, circle_radius, circle_radius*2]);
    }
}
