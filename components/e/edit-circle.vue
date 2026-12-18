<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/t/tyx-v6y1r.css';
import '../../css/r/row_ybc2f.css';
import '../../css/k/kdown3bbh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="tyx-v6y1r"/><path class="row_ybc2f"/><path class="kdown3bbh"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:edit-circle" /></template>
