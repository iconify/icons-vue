<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/o/ogl8thbkd.css';
import '../../css/i/i5z0z5bdf.css';
import '../../css/f/fwgmdib4c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ogl8thbkd"/><path class="i5z0z5bdf"/><path class="ogl8thbkd"/><path class="i5z0z5bdf"/><path class="fwgmdib4c"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:align-start-vertical-duotone" /></template>
