<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/lb_5ccc9w.css';
import '../../css/q/qwfunx1xg.css';
import '../../css/f/f7z5x_bhc.css';
import '../../css/n/nxobwlaew.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="lb_5ccc9w"/><path class="qwfunx1xg"/><path class="f7z5x_bhc"/><path class="nxobwlaew"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:user-sync" /></template>
