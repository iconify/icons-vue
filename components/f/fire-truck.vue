<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/s/s3j65dbga.css';
import '../../css/s/s_wp055nf.css';
import '../../css/x/xenr55hzn.css';
import '../../css/t/t38kzn5el.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="s3j65dbga"/><line x1="9" x2="15" y1="17" y2="17"/><circle class="s_wp055nf"/><circle class="xenr55hzn"/><path class="t38kzn5el"/><line x1="3" x2="12" y1="6.5" y2="6.5"/><line x1="5" x2="5" y1="6.5" y2="10"/><line x1="8.5" x2="8.5" y1="6.5" y2="10"/><line x1="12" x2="12" y1="6.5" y2="10"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:fire-truck" /></template>
