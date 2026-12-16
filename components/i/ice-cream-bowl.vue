<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/a/amlw7iv8t.css';
import '../../css/g/gjil53bha.css';
import '../../css/f/fs3jhybjb.css';
import '../../css/v/v06nwygdr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="amlw7iv8t"/><path class="gjil53bha wm-a"/><circle class="fs3jhybjb wm-a"/><path class="v06nwygdr wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:ice-cream-bowl" /></template>
