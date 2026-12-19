<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/f/fvfuc-jrm.css';
import '../../css/m/mvx2gt37q.css';
import '../../css/d/dd4jqlbvr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="fvfuc-jrm"/><path class="mvx2gt37q"/><path class="dd4jqlbvr"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:direct-notification" /></template>
