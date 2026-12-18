<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/n/nc303j8ur.css';
import '../../css/r/rqad3rgfm.css';
import '../../css/u/uqxxf36ek.css';
import '../../css/g/gb92yui6b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="nc303j8ur"/><circle class="rqad3rgfm"/><line x1="17" x2="17" y1="17.5" y2="21"/><circle class="uqxxf36ek"/><line x1="15.5" x2="15.5" y1="6.75" y2="10"/><path class="gb92yui6b"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:air-compressor" /></template>
