<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/d/dau6xu-gm.css';
import '../../css/h/hz-d-y9vh.css';
import '../../css/h/hslweee7e.css';
import '../../css/x/xvg01pjnr.css';
import '../../css/d/d-puqxinj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="dau6xu-gm"/><line x1="3" x2="21" y1="7" y2="7"/><line x1="9" x2="9" y1="7" y2="21"/><line x1="15" x2="15" y1="7" y2="21"/><circle class="hz-d-y9vh"/><circle class="hslweee7e"/><circle class="xvg01pjnr"/><path class="d-puqxinj"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:swimlane" /></template>
