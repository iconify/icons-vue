<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vxk0rbf9p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vxk0rbf9p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:hexagon-chevron-diverge-up-simple" /></template>
