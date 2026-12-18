<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/o/ons53cb4g.css';
import '../../css/l/ld4tp2b8a.css';
import '../../css/r/r2p-q3bzd.css';
import '../../css/r/r2gc5ve2f.css';
import '../../css/j/jj4abibme.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="ons53cb4g"/><path class="ld4tp2b8a"/><path class="r2p-q3bzd"/><circle class="r2gc5ve2f"/><circle class="jj4abibme"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:solar-system" /></template>
