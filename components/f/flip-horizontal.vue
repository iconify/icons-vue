<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/n/ni84unbiu.css';
import '../../css/a/a6rtahbog.css';
import '../../css/i/i_5ai5b-y.css';
import '../../css/i/ivv_5yb9r.css';
import '../../css/o/o1a_9emmk.css';
import '../../css/x/xhoh5ub6f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ni84unbiu"/><path class="a6rtahbog"/><path class="i_5ai5b-y"/><path class="ivv_5yb9r"/><path class="o1a_9emmk"/><path class="xhoh5ub6f"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:flip-horizontal" /></template>
