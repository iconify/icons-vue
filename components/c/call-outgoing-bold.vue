<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/r/re3i00biu.css';
import '../../css/x/x1ulq7zja.css';
import '../../css/r/rh9cileug.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="re3i00biu"/><path class="x1ulq7zja"/><path class="rh9cileug"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:call-outgoing-bold" /></template>
