<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/s/s__8w9brr.css';
import '../../css/a/anbeooe_n.css';
import '../../css/n/n52mgrb1s.css';
import '../../css/l/l0arr5bwi.css';
import '../../css/x/xek05v02k.css';
import '../../css/a/aqt_srb8c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="s__8w9brr"/><path class="anbeooe_n"/><g class="n52mgrb1s"><path class="l0arr5bwi"/><path class="xek05v02k"/></g><path class="aqt_srb8c"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:gallery-export-twotone" /></template>
