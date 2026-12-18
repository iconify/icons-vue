<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/n/netzyftyo.css';
import '../../css/z/ze_2o-vxp.css';
import '../../css/l/laumppkbd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="netzyftyo"/><path class="ze_2o-vxp"/><path class="laumppkbd"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:fireplace" /></template>
