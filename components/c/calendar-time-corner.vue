<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/ww9j_up2d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ww9j_up2d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:calendar-time-corner" /></template>
