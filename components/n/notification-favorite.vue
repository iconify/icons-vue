<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/mvx2gt37q.css';
import '../../css/d/dd4jqlbvr.css';
import '../../css/t/tt20ulbro.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="mvx2gt37q"/><path class="dd4jqlbvr"/><path class="tt20ulbro"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:notification-favorite" /></template>
