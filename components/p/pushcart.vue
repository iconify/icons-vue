<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/mh8nwsblc.css';
import '../../css/p/pqv98cxst.css';
import '../../css/a/a17h8mbsv.css';
import '../../css/d/drbsd3b3l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="mh8nwsblc"/><line x1="5.5" x2="5.5" y1="8.5" y2="12"/><line x1="13.5" x2="13.5" y1="8.5" y2="12"/><rect class="pqv98cxst"/><path class="a17h8mbsv"/><circle class="drbsd3b3l"/><line x1="13" x2="13" y1="16.5" y2="21"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:pushcart" /></template>
