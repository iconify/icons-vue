<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fz1kytbth.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fz1kytbth"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:line-point-diamond" /></template>
