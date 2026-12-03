# L3D visual results

Clips behind the compare page for *Where Does a VLM Robot Agent Still Need Explicit 3D?* (16-825 Learning for 3D Vision, Fall 2026, CMU).

Layout: `<task>/<setting>/<method>_run<N>.gif`. Settings: `plain`, `randomized` (random clutter and textures); peg insertion also has `darker`, `green_peg`, `blue_box`, `green_peg_blue_box`, `clutter_4_objects`, `clutter_8_objects`, `smaller_peg`, `larger_peg`. Methods: `ours` (VLM + depth tool), `taskframe` (task-frame policy), `table_plane`, `vlm_predicts_depth`, `gt_contacts` (executor on ground-truth contacts), `expert` (RoboTwin 2.0 demo).

Peg insertion `ours` clips are key frames from still strips (start, grasp, align, insert); `taskframe` clips are full rollouts (left: camera view, right: close-up of the hole). `randomized` clips are illustrations; our agent was not scored on those scenes.

## Hit block with hammer

- [hit_block_with_hammer/plain/expert_run1.gif](hit_block_with_hammer/plain/expert_run1.gif)
- [hit_block_with_hammer/plain/ours_run1.gif](hit_block_with_hammer/plain/ours_run1.gif)

## Peg insertion

- [peg_insertion/blue_box/ours_run1.gif](peg_insertion/blue_box/ours_run1.gif)
- [peg_insertion/blue_box/ours_run2.gif](peg_insertion/blue_box/ours_run2.gif)
- [peg_insertion/blue_box/taskframe_run1.gif](peg_insertion/blue_box/taskframe_run1.gif)
- [peg_insertion/clutter_4_objects/taskframe_run1.gif](peg_insertion/clutter_4_objects/taskframe_run1.gif)
- [peg_insertion/clutter_8_objects/taskframe_run1.gif](peg_insertion/clutter_8_objects/taskframe_run1.gif)
- [peg_insertion/darker/taskframe_run1.gif](peg_insertion/darker/taskframe_run1.gif)
- [peg_insertion/green_peg/taskframe_run1.gif](peg_insertion/green_peg/taskframe_run1.gif)
- [peg_insertion/green_peg_blue_box/taskframe_run1.gif](peg_insertion/green_peg_blue_box/taskframe_run1.gif)
- [peg_insertion/larger_peg/taskframe_run1.gif](peg_insertion/larger_peg/taskframe_run1.gif)
- [peg_insertion/plain/ours_run1.gif](peg_insertion/plain/ours_run1.gif)
- [peg_insertion/plain/taskframe_run1.gif](peg_insertion/plain/taskframe_run1.gif)
- [peg_insertion/smaller_peg/taskframe_run1.gif](peg_insertion/smaller_peg/taskframe_run1.gif)

## Press alarm clock unseen

- [press_alarm_clock_unseen/plain/expert_run1.gif](press_alarm_clock_unseen/plain/expert_run1.gif)
- [press_alarm_clock_unseen/plain/ours_run1.gif](press_alarm_clock_unseen/plain/ours_run1.gif)

## Press the stapler

- [press_the_stapler/plain/expert_run1.gif](press_the_stapler/plain/expert_run1.gif)
- [press_the_stapler/plain/gt_contacts_run1.gif](press_the_stapler/plain/gt_contacts_run1.gif)

## Put container on plate

- [put_container_on_plate/plain/expert_run1.gif](put_container_on_plate/plain/expert_run1.gif)
- [put_container_on_plate/plain/gt_contacts_run1.gif](put_container_on_plate/plain/gt_contacts_run1.gif)
- [put_container_on_plate/plain/table_plane_run1.gif](put_container_on_plate/plain/table_plane_run1.gif)
- [put_container_on_plate/plain/vlm_predicts_depth_run1.gif](put_container_on_plate/plain/vlm_predicts_depth_run1.gif)

## Put cup on coaster

- [put_cup_on_coaster/plain/expert_run1.gif](put_cup_on_coaster/plain/expert_run1.gif)
- [put_cup_on_coaster/plain/ours_run1.gif](put_cup_on_coaster/plain/ours_run1.gif)
- [put_cup_on_coaster/plain/table_plane_run1.gif](put_cup_on_coaster/plain/table_plane_run1.gif)
- [put_cup_on_coaster/plain/vlm_predicts_depth_run1.gif](put_cup_on_coaster/plain/vlm_predicts_depth_run1.gif)
- [put_cup_on_coaster/randomized/gt_contacts_run1.gif](put_cup_on_coaster/randomized/gt_contacts_run1.gif)
- [put_cup_on_coaster/randomized/gt_contacts_run2.gif](put_cup_on_coaster/randomized/gt_contacts_run2.gif)

## Put mouse on stand

- [put_mouse_on_stand/plain/expert_run1.gif](put_mouse_on_stand/plain/expert_run1.gif)
- [put_mouse_on_stand/plain/ours_run1.gif](put_mouse_on_stand/plain/ours_run1.gif)
- [put_mouse_on_stand/randomized/gt_contacts_run1.gif](put_mouse_on_stand/randomized/gt_contacts_run1.gif)

## Ring the bell

- [ring_the_bell/plain/expert_run1.gif](ring_the_bell/plain/expert_run1.gif)
- [ring_the_bell/plain/gt_contacts_run1.gif](ring_the_bell/plain/gt_contacts_run1.gif)
- [ring_the_bell/randomized/gt_contacts_run1.gif](ring_the_bell/randomized/gt_contacts_run1.gif)
- [ring_the_bell/randomized/gt_contacts_run2.gif](ring_the_bell/randomized/gt_contacts_run2.gif)
