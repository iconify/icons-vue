<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/f/f8cqnjbhh.css';
import '../../css/x/x1ulq7zja.css';
import '../../css/r/rh9cileug.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="f8cqnjbhh"/><path class="x1ulq7zja"/><path class="rh9cileug"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:call-received-bold" /></template>
