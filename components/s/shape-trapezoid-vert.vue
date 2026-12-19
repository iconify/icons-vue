<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jokig0pbm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jokig0pbm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:shape-trapezoid-vert" /></template>
