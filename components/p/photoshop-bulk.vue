<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/t/tth3z9bhk.css';
import '../../css/y/yww6pdbuq.css';
import '../../css/g/gyw6grbuk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="tth3z9bhk"/><path class="yww6pdbuq"/><path class="gyw6grbuk"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:photoshop-bulk" /></template>
