<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/z/zistk-b0s.css';
import '../../css/o/ohjmc4f6f.css';
import '../../css/h/hgjyjobhk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="zistk-b0s"/><path class="zistk-b0s"/><path class="ohjmc4f6f"/><path class="hgjyjobhk"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:message-alert-duotone" /></template>
