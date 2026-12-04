<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wy9577onf.css';
import '../../css/n/nimp79szz.css';
import '../../css/x/x684ewb-b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="wy9577onf"/><path class="nimp79szz"/><path class="x684ewb-b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:gstreamer" /></template>
