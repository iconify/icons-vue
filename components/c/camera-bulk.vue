<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/o/oq03fpbwr.css';
import '../../css/p/p__hmlbrf.css';
import '../../css/l/lql90bcan.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="oq03fpbwr"/><path class="p__hmlbrf"/><path class="lql90bcan"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:camera-bulk" /></template>
