<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/b/bkepm-epa.css';
import '../../css/m/m30twu34n.css';
import '../../css/z/z0ngnbbvs.css';
import '../../css/x/xbx62wbgb.css';
import '../../css/p/pob-rub0r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="bkepm-epa"/><path class="m30twu34n"/><line x1="7.5" x2="12" y1="11.25" y2="11.25"/><circle class="z0ngnbbvs"/><line x1="18.25" x2="18.25" y1="10.75" y2="13.5"/><circle class="xbx62wbgb"/><path class="pob-rub0r"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:hovercraft" /></template>
