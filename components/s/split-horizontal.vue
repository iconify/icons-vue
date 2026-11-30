<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/x/x64w0obso.css';
import '../../css/a/a6rtahbog.css';
import '../../css/q/qjib61blw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="x64w0obso"/><path class="a6rtahbog"/><path class="qjib61blw"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:split-horizontal" /></template>
