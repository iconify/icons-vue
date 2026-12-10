<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":16,"height":16};
const content = `<path class="v0birwx6n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fluent:shield-checkmark-16-filled" /></template>
<style>
.v0birwx6n {
  fill: currentColor;
  d: path("M10.5 6a4.5 4.5 0 1 1 0 9a4.5 4.5 0 0 1 0-9M7.715 1.09c.17-.12.4-.12.57 0c2.366 1.655 5.24 2.058 5.284 2.06c.25.03.431.25.431.5v2.607a5.5 5.5 0 0 0-7.247 8.268C5.053 13.708 2 11.73 2 8V3.65c0-.25.19-.46.43-.5c.045-.002 2.929-.414 5.285-2.06m5.139 7.556a.5.5 0 0 0-.707 0L9.5 11.293l-.646-.646a.5.5 0 1 0-.708.707l1 1a.5.5 0 0 0 .708 0l3-3a.5.5 0 0 0 0-.708");
}

</style>
