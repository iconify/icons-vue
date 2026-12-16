<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/d/dvjn2sbvt.css';
import '../../css/t/tk4fu5bkl.css';
import '../../css/j/j2dcn5b9q.css';
import '../../css/g/glqecgq_h.css';
import '../../css/a/a6xjm5bpz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="dvjn2sbvt wm-k"/><path class="tk4fu5bkl wm-a"/><path class="j2dcn5b9q wm-shadow"/><path class="glqecgq_h wm-k"/><path class="a6xjm5bpz wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:ham-engrave" /></template>
