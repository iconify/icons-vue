<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/f/f8cqnjbhh.css';
import '../../css/o/o18hzqbxf.css';
import '../../css/r/rh9cileug.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="f8cqnjbhh"/><path class="o18hzqbxf"/><path class="rh9cileug"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:call-received-bulk" /></template>
