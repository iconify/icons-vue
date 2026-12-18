<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/a/ad9pmiw-o.css';
import '../../css/c/cljtplxzd.css';
import '../../css/b/befrb5cvt.css';
import '../../css/p/p0jp7-bvc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="ad9pmiw-o"/><path class="cljtplxzd"/><line x1="2.75" x2="4" y1="17.5" y2="17.5"/><line x1="8" x2="9.25" y1="17.5" y2="17.5"/><circle class="befrb5cvt"/><circle class="p0jp7-bvc"/><line x1="13.75" x2="14.75" y1="13.75" y2="13.75"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:semi-truck" /></template>
