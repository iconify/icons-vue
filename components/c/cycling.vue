<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/w/w76keffup.css';
import '../../css/m/m_l3qlb4o.css';
import '../../css/j/j2scy2b4u.css';
import '../../css/w/wm_vr5gxr.css';
import '../../css/o/ot5houods.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="w76keffup"/><path class="m_l3qlb4o"/><circle class="j2scy2b4u"/><circle class="wm_vr5gxr"/><path class="ot5houods"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:cycling" /></template>
