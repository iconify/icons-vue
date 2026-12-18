<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y3pmu-jpc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="y3pmu-jpc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:hexagon" /></template>
