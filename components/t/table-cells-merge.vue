<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/x/xftrecc6u.css';
import '../../css/n/n7mqysb2p.css';
import '../../css/p/p_235k1wb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="xftrecc6u"/><line x1="12" x2="12" y1="3.5" y2="7"/><line x1="12" x2="12" y1="17" y2="20.5"/><line x1="5.5" x2="10" y1="12" y2="12"/><path class="n7mqysb2p"/><line x1="18.5" x2="14" y1="12" y2="12"/><path class="p_235k1wb"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:table-cells-merge" /></template>
