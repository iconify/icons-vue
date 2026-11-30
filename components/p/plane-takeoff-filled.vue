<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/x/xia2dxbwa.css';
import '../../css/u/ur5z7tctv.css';
import '../../css/e/eisa2cb9u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="xia2dxbwa"/><path class="ur5z7tctv"/><path class="eisa2cb9u"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:plane-takeoff-filled" /></template>
