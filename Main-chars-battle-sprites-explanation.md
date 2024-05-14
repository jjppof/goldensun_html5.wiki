Ideally, battle sprites (chars and weapons) must have the following animations:

- attack_back
- attack_front
- idle_back
- idle_front
- cast_back
- cast_front
- cast_init_back
- cast_init_front
- damage_back
- damage_front
- downed_back
- downed_front
- attack_init_back
- attack_init_front

Considering we have the following sprites as an example:

ID 1:
![00](https://github.com/jjppof/goldensun_html5/assets/7890647/8db6f71d-0719-44bc-8a77-1e827adad969)

ID 2:
![01](https://github.com/jjppof/goldensun_html5/assets/7890647/854ac219-9adc-4ac2-935f-9b65c1f69407)

ID 3:
![00](https://github.com/jjppof/goldensun_html5/assets/7890647/67abb837-8072-43f0-945d-bfd94424e4ce)

ID 4:
![01](https://github.com/jjppof/goldensun_html5/assets/7890647/37eb76b1-686f-4531-a68c-d8cd2d781d48)

ID 5:
![00](https://github.com/jjppof/goldensun_html5/assets/7890647/0aa78ed7-f842-4fde-a19d-124807a620bc)

ID 6:
![01](https://github.com/jjppof/goldensun_html5/assets/7890647/7bc5f604-2aa3-4f32-bcb1-4f1916a5f9ec)

ID 7:
![00](https://github.com/jjppof/goldensun_html5/assets/7890647/7f25f685-7054-4e49-97df-8e62db743f02)

ID 8:
![01](https://github.com/jjppof/goldensun_html5/assets/7890647/8df3bd8f-3eda-4cfc-8208-2d802e4cdfdd)

ID 9:
![00](https://github.com/jjppof/goldensun_html5/assets/7890647/c72925af-5b6f-450a-9e38-3985bd6a7b09)

ID 10:
![00](https://github.com/jjppof/goldensun_html5/assets/7890647/82ab4cf3-b309-4f5f-9642-dc906a93955f)

ID 11:
![00](https://github.com/jjppof/goldensun_html5/assets/7890647/6d047de4-7266-4cb0-b9b0-5ad0e3d0bf1b)

ID 12:
![00](https://github.com/jjppof/goldensun_html5/assets/7890647/a8b6cf6a-34bb-47d1-969b-87c9e3123584)

ID 13:
![00](https://github.com/jjppof/goldensun_html5/assets/7890647/423056db-9ed7-4982-b99b-81fa2c669e80)

ID 14:
![00](https://github.com/jjppof/goldensun_html5/assets/7890647/9de9fc07-0174-44df-be50-1bc986e08e7d)

ID 15:
![00](https://github.com/jjppof/goldensun_html5/assets/7890647/d80ee432-9140-427e-a621-a82d1e65e8a5)

ID 16:
![01](https://github.com/jjppof/goldensun_html5/assets/7890647/c91d7b56-3962-46a0-ae64-81f0be28fdf4)

ID 17:
![02](https://github.com/jjppof/goldensun_html5/assets/7890647/74bb1634-ea97-460f-b724-2b470ca3ea94)

ID 18:
![00](https://github.com/jjppof/goldensun_html5/assets/7890647/6cd970e9-57fe-4156-9b92-d422e5d4175c)

ID 19:
![01](https://github.com/jjppof/goldensun_html5/assets/7890647/3ac703eb-cbaf-416c-b07b-c63463e697ba)

ID 20:
![02](https://github.com/jjppof/goldensun_html5/assets/7890647/167a4c5c-aebf-4662-8d60-61f493bedfc8)

Here are the animations compositions:

- attack_back:
  - ID 1 + ID 2
  - GSTLA Editor ID: 7 + 9
  - loop false

![00](https://github.com/jjppof/goldensun_html5/assets/7890647/8db6f71d-0719-44bc-8a77-1e827adad969)
![01](https://github.com/jjppof/goldensun_html5/assets/7890647/854ac219-9adc-4ac2-935f-9b65c1f69407)

- attack_front:
  - ID 3 + ID 4
  - GSTLA Editor ID: 6 + 8 (need flip)
  - loop false

![00](https://github.com/jjppof/goldensun_html5/assets/7890647/67abb837-8072-43f0-945d-bfd94424e4ce)
![01](https://github.com/jjppof/goldensun_html5/assets/7890647/37eb76b1-686f-4531-a68c-d8cd2d781d48)

- idle_back:
  - ID 15 + ID 16 + ID 17
  - GSTLA Editor ID: 1 + 3 + 5
  - loop true

![00](https://github.com/jjppof/goldensun_html5/assets/7890647/d80ee432-9140-427e-a621-a82d1e65e8a5)
![01](https://github.com/jjppof/goldensun_html5/assets/7890647/c91d7b56-3962-46a0-ae64-81f0be28fdf4)
![02](https://github.com/jjppof/goldensun_html5/assets/7890647/74bb1634-ea97-460f-b724-2b470ca3ea94)

- idle_front:
  - ID 18 + ID 19 + ID 20
  - GSTLA Editor ID: 0 + 2 + 4 (need flip)
  - loop true

![00](https://github.com/jjppof/goldensun_html5/assets/7890647/6cd970e9-57fe-4156-9b92-d422e5d4175c)
![01](https://github.com/jjppof/goldensun_html5/assets/7890647/3ac703eb-cbaf-416c-b07b-c63463e697ba)
![02](https://github.com/jjppof/goldensun_html5/assets/7890647/167a4c5c-aebf-4662-8d60-61f493bedfc8)

- cast_back:
  - ID 5 + ID 6
  - GSTLA Editor ID: 15 + 17
  - loop true

![00](https://github.com/jjppof/goldensun_html5/assets/7890647/0aa78ed7-f842-4fde-a19d-124807a620bc)
![01](https://github.com/jjppof/goldensun_html5/assets/7890647/7bc5f604-2aa3-4f32-bcb1-4f1916a5f9ec)

- cast_front:
  - ID 7 + ID 8
  - GSTLA Editor ID: 14 + 16 (need flip)
  - loop true

![00](https://github.com/jjppof/goldensun_html5/assets/7890647/7f25f685-7054-4e49-97df-8e62db743f02)
![01](https://github.com/jjppof/goldensun_html5/assets/7890647/8df3bd8f-3eda-4cfc-8208-2d802e4cdfdd)

- cast_init_back:
  - ID 9 + ID 5 + ID 6
  - GSTLA Editor ID: 13 + 15 + 17
  - loop false

![00](https://github.com/jjppof/goldensun_html5/assets/7890647/c72925af-5b6f-450a-9e38-3985bd6a7b09)
![00](https://github.com/jjppof/goldensun_html5/assets/7890647/0aa78ed7-f842-4fde-a19d-124807a620bc)
![01](https://github.com/jjppof/goldensun_html5/assets/7890647/7bc5f604-2aa3-4f32-bcb1-4f1916a5f9ec)

- cast_init_front:
  - ID 10 + ID 7 + ID 8
  - GSTLA Editor ID: 12 + 14 + 16 (need flip)
  - loop false

![00](https://github.com/jjppof/goldensun_html5/assets/7890647/82ab4cf3-b309-4f5f-9642-dc906a93955f)
![00](https://github.com/jjppof/goldensun_html5/assets/7890647/7f25f685-7054-4e49-97df-8e62db743f02)
![01](https://github.com/jjppof/goldensun_html5/assets/7890647/8df3bd8f-3eda-4cfc-8208-2d802e4cdfdd)

- damage_back:
  - ID 11
  - GSTLA Editor ID: 11
  - loop false

![00](https://github.com/jjppof/goldensun_html5/assets/7890647/6d047de4-7266-4cb0-b9b0-5ad0e3d0bf1b)

- damage_front:
  - ID 12
  - GSTLA Editor ID: 10 (need flip)
  - loop false

![00](https://github.com/jjppof/goldensun_html5/assets/7890647/a8b6cf6a-34bb-47d1-969b-87c9e3123584)

- downed_back
  - ID 13
  - GSTLA Editor ID: 19
  - loop false

![00](https://github.com/jjppof/goldensun_html5/assets/7890647/423056db-9ed7-4982-b99b-81fa2c669e80)

- downed_front
  - ID 14
  - GSTLA Editor ID: 18 (need flip)
  - loop false

![00](https://github.com/jjppof/goldensun_html5/assets/7890647/9de9fc07-0174-44df-be50-1bc986e08e7d)

- attack_init_back
  - ID 1
  - GSTLA Editor ID: 7
  - loop false

![00](https://github.com/jjppof/goldensun_html5/assets/7890647/8db6f71d-0719-44bc-8a77-1e827adad969)

- attack_init_front
  - ID 3
  - GSTLA Editor ID: 6 (need flip)
  - loop false

![00](https://github.com/jjppof/goldensun_html5/assets/7890647/67abb837-8072-43f0-945d-bfd94424e4ce)