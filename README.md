# bboxes_kpoints_msgs

Extended message including skeleton keypoints for [bbox_ex_msgs](https://github.com/Ar-Ray-code/bbox_ex_msgs)

## msgs/BoundingBoxesKeypoints.msg

- header (std_msgs/Header)
- image_header (std_msgs/Header)
- bounding_boxes (BoundingBoxKeypoints[])

## msgs/BoundingBoxKeypoints.msg

- probability (float32)
- xmin (uint16)
- ymin (uint16)
- xmax (uint16)
- ymax (uint16)
- id (uint16)
- img_width (uint16)
- img_height (uint16)
- center_dist (uint32)
- class_id (string)
- class_id_int (int16)
- keypoints (Keypoint[])

## msgs/Keypoint.msg
- x (float32)
- y (float32)
- score (float32)
