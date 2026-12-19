<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/lhyx2vbqt.css';
import '../../css/n/n52mgrb1s.css';
import '../../css/i/ib164qb-i.css';
import '../../css/x/xl742sbow.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="lhyx2vbqt"/><g class="n52mgrb1s"><path class="ib164qb-i"/><path class="xl742sbow"/></g></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:import-2-twotone" /></template>
