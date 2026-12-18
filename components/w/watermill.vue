<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/h/hxlu8obxp.css';
import '../../css/e/eukjh6xip.css';
import '../../css/n/n7hzxjbsn.css';
import '../../css/x/xkgpuwl6p.css';
import '../../css/d/daf106bif.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="hxlu8obxp"/><circle class="eukjh6xip"/><path class="n7hzxjbsn"/><rect class="xkgpuwl6p"/><path class="daf106bif"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:watermill" /></template>
