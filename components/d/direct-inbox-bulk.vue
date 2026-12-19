<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/n/ne63mnbwr.css';
import '../../css/f/fqfo3z1lb.css';
import '../../css/v/v5eydpbjl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ne63mnbwr"/><path class="fqfo3z1lb"/><path class="v5eydpbjl"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:direct-inbox-bulk" /></template>
