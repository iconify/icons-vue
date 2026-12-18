<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/c/c05bm7a3r.css';
import '../../css/v/v7was8bsm.css';
import '../../css/l/l_39uob3r.css';
import '../../css/q/q1w27ebwc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="c05bm7a3r"/><circle class="v7was8bsm"/><path class="l_39uob3r"/><line x1="2.75" x2="15.25" y1="20.5" y2="20.5"/><line x1="14.5" x2="14.5" y1="10.5" y2="14.5"/><path class="q1w27ebwc"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:winch" /></template>
