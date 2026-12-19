<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/ukt4-0bwf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ukt4-0bwf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:video-camera-dot" /></template>
