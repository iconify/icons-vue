<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/s/sikiigklf.css';
import '../../css/c/c_npl4bno.css';
import '../../css/p/p2wh724kv.css';
import '../../css/e/ekpdw-ouy.css';
import '../../css/d/dmzu3ubtm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="sikiigklf"/><line x1="8.5" x2="8.5" y1="10" y2="21"/><line x1="15.5" x2="15.5" y1="12" y2="21"/><circle class="c_npl4bno"/><circle class="p2wh724kv"/><circle class="ekpdw-ouy"/><circle class="dmzu3ubtm"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:city" /></template>
