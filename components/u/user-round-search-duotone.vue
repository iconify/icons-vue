<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/g/gpww_x41c.css';
import '../../css/j/jftc9fpkx.css';
import '../../css/n/n73pbuwgr.css';
import '../../css/l/lfg29bdov.css';
import '../../css/o/olhab5cvt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="gpww_x41c"/><path class="jftc9fpkx"/><path class="n73pbuwgr"/><path class="jftc9fpkx"/><path class="lfg29bdov"/><path class="n73pbuwgr"/><path class="olhab5cvt"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:user-round-search-duotone" /></template>
