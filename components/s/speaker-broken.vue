<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j7fmnlb4r.css';
import '../../css/v/v54b7ibsq.css';
import '../../css/q/q6synmocd.css';
import '../../css/x/xzb0r6bhc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="v54b7ibsq"/><path class="q6synmocd"/><path class="xzb0r6bhc"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:speaker-broken" /></template>
