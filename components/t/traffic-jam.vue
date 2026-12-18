<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/b/bsnfenbgr.css';
import '../../css/v/vb9m5rb-f.css';
import '../../css/k/kj6xhmb1l.css';
import '../../css/c/cc15e_7ez.css';
import '../../css/f/fxgfzmbfv.css';
import '../../css/y/yt9s3yawl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="bsnfenbgr"/><circle class="vb9m5rb-f"/><path class="kj6xhmb1l"/><rect class="cc15e_7ez"/><line x1="10.31" x2="10.31" y1="18.75" y2="20.25"/><line x1="18.19" x2="18.19" y1="18.75" y2="20.25"/><circle class="fxgfzmbfv"/><circle class="yt9s3yawl"/><line x1="12.94" x2="15.56" y1="16.5" y2="16.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:traffic-jam" /></template>
