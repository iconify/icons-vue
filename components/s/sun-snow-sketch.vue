<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/l/l2u-0zbpo.css';
import '../../css/s/sz4szq43x.css';
import '../../css/t/t8z1zzb7g.css';
import '../../css/t/ts8rdcbfp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="l2u-0zbpo"/><path class="sz4szq43x wm-a"/><path class="t8z1zzb7g wm-k"/><path class="ts8rdcbfp wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:sun-snow-sketch" /></template>
