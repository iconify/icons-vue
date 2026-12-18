<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/lqlx9abjh.css';
import '../../css/x/xwhodgnpc.css';
import '../../css/c/cvsdutv5o.css';
import '../../css/a/aecbx2cwx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="lqlx9abjh"/><line x1="2.5" x2="21.5" y1="11.5" y2="11.5"/><path class="xwhodgnpc"/><circle class="cvsdutv5o"/><circle class="aecbx2cwx"/><line x1="13.5" x2="17.5" y1="8.25" y2="8.25"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:synthesizer" /></template>
