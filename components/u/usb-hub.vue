<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/r/rknp6mzoj.css';
import '../../css/t/t9wi8zaef.css';
import '../../css/w/w0lpscc_s.css';
import '../../css/l/lp3s9lbin.css';
import '../../css/q/qqv2suj0m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="rknp6mzoj"/><rect class="t9wi8zaef"/><line x1="7.75" x2="10.75" y1="6" y2="6"/><rect class="w0lpscc_s"/><line x1="7.75" x2="10.75" y1="11.5" y2="11.5"/><rect class="lp3s9lbin"/><line x1="7.75" x2="10.75" y1="17" y2="17"/><path class="qqv2suj0m"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:usb-hub" /></template>
