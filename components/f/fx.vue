<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ft5dv1b6b.css';
import '../../css/q/qt-a25bin.css';
import '../../css/y/y1fl47bxx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":180,"height":180};
const content = `<g class="ft5dv1b6b"><rect class="qt-a25bin"/><path class="y1fl47bxx"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:fx" /></template>
