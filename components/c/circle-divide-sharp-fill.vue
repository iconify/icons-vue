<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="un6dq2ker"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:circle-divide-sharp-fill" /></template>
<style>
.un6dq2ker {
  fill: currentColor;
  fill-rule: evenodd;
  d: path("M12 1C17.937 1 23 6.0629 23 12C23 17.937 17.937 23 12 23C6.0629 23 1 17.937 1 12C1 6.0629 6.0629 1 12 1ZM12 15C11.1716 15 10.5 15.6716 10.5 16.5C10.5 17.3284 11.1716 18 12 18C12.8284 18 13.5 17.3284 13.5 16.5C13.5 15.6716 12.8284 15 12 15ZM7 11L7 13L17 13L17 11L7 11ZM12 6C11.1716 6 10.5 6.6716 10.5 7.5C10.5 8.3284 11.1716 9 12 9C12.8284 9 13.5 8.3284 13.5 7.5C13.5 6.6716 12.8284 6 12 6Z");
}

</style>
