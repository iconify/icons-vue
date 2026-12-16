<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/u/unwjc6bdv.css';
import '../../css/a/a3_jgl5ws.css';
import '../../css/m/mvqmipbvn.css';
import '../../css/l/lcgl5cbgx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="unwjc6bdv"/><path class="a3_jgl5ws wm-a"/><path class="mvqmipbvn wm-k"/><path class="lcgl5cbgx wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:caravan-sketch" /></template>
