<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="p22x_ky0r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:compass-down-left-fill-sharp" /></template>
<style>
.p22x_ky0r {
  fill: currentColor;
  d: path("M11 5a1 1 0 0 0 2 0V2.049A10.01 10.01 0 0 1 21.951 11H19a1 1 0 0 0 0 2h2.951A10.01 10.01 0 0 1 13 21.951V19a1 1 0 0 0-2 0v2.951A10.01 10.01 0 0 1 2.049 13H5a1 1 0 0 0 0-2H2.049A10.01 10.01 0 0 1 11 2.049Zm-.804 9.981l5-1a1.001 1.001 0 0 0-.392-1.962l-3.529.706l.706-3.529a1.001 1.001 0 0 0-1.962-.392l-1 5a1 1 0 0 0 1.177 1.177");
}

</style>
