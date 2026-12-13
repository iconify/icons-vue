<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bec2habfs.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/o/ocxr2abfp.css';
import '../../css/g/gj14tq4vp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bec2habfs secondary"/><g class="dt0cm9dhy primary"><path class="ocxr2abfp"/><path class="gj14tq4vp"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:nodejs-duo" /></template>
