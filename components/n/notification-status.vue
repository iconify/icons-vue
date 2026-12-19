<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/mvx2gt37q.css';
import '../../css/s/sfz758big.css';
import '../../css/x/xf-4ak9cn.css';
import '../../css/d/dd4jqlbvr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="mvx2gt37q"/><path class="sfz758big"/><path class="xf-4ak9cn"/><path class="dd4jqlbvr"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:notification-status" /></template>
