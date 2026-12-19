<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tt3s-ov5m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tt3s-ov5m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:calendar-circle-bold" /></template>
