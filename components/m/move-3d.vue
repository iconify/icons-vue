<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/g/gmstibmbn.css';
import '../../css/o/o9j6z4ber.css';
import '../../css/d/dg2jbhbvr.css';
import '../../css/a/av_ows-9h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="gmstibmbn"/><line x1="12" x2="12" y1="11.25" y2="3.25"/><path class="o9j6z4ber"/><line x1="10.4" x2="4.25" y1="15.1" y2="20.75"/><path class="dg2jbhbvr"/><line x1="13.6" x2="19.75" y1="15.1" y2="20.75"/><path class="av_ows-9h"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:move-3d" /></template>
