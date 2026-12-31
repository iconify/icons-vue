<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="tw-d_436w"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:diamond-x-sharp-fill" /></template>
<style>
.tw-d_436w {
  fill: currentColor;
  fill-rule: evenodd;
  d: path("M12.7071 1.2929L22.7071 11.2929C22.8946 11.4804 23 11.7348 23 12C23 12.2652 22.8946 12.5196 22.7071 12.7071L12.7071 22.7071C12.5196 22.8946 12.2652 23 12 23C11.7348 23 11.4804 22.8946 11.2929 22.7071L1.2929 12.7071C1.1054 12.5196 1 12.2652 1 12C1 11.7348 1.1054 11.4804 1.2929 11.2929L11.2929 1.2929C11.4804 1.1054 11.7348 1 12 1C12.2652 1 12.5196 1.1054 12.7071 1.2929ZM13.4142 12L15.5 9.9142L14.0858 8.5L12 10.5858L9.9142 8.5L8.5 9.9142L10.5858 12L8.5 14.0858L9.9142 15.5L12 13.4142L14.0858 15.5L15.5 14.0858Z");
}

</style>
