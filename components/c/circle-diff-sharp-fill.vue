<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="pi12i_yag"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:circle-diff-sharp-fill" /></template>
<style>
.pi12i_yag {
  fill: currentColor;
  fill-rule: evenodd;
  d: path("M12 1C17.937 1 23 6.0629 23 12C23 17.937 17.937 23 12 23C6.0629 23 1 17.937 1 12C1 6.0629 6.0629 1 12 1ZM13 11L16 11L16 9L13 9L13 6L11 6L11 9L8 9L8 11L11 11L11 14L13 14ZM8.5 16L8.5 18L15.5 18L15.5 16Z");
}

</style>
