<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/f/fdslkgbsw.css';
import '../../css/x/x60frkw6w.css';
import '../../css/q/qkacyrwvc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="fdslkgbsw"/><path class="wm-a x60frkw6w"/><path class="qkacyrwvc"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:bluetooth-connected-duo" /></template>
