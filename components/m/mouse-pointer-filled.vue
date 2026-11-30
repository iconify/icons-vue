<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/d/dnzrprbvg.css';
import '../../css/q/qyxbndbbh.css';
import '../../css/k/ksfyq8b5n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="dnzrprbvg"/><path class="qyxbndbbh"/><path class="ksfyq8b5n"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:mouse-pointer-filled" /></template>
