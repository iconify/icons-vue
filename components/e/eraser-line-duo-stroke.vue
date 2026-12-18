<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/h93h9cblx.css';
import '../../css/r/r8-glbbsi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="h93h9cblx"/><path class="r8-glbbsi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:eraser-line-duo-stroke" /></template>
