<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/g/gm9k9zoix.css';
import '../../css/z/zgbc1nbby.css';
import '../../css/y/y0sh2wbgf.css';
import '../../css/l/l83134shc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="gm9k9zoix"/><rect class="zgbc1nbby"/><rect class="y0sh2wbgf"/><rect class="l83134shc"/><line x1="6.5" x2="17.5" y1="4.75" y2="4.75"/><line x1="6.5" x2="17.5" y1="19.25" y2="19.25"/><line x1="4.75" x2="4.75" y1="6.5" y2="17.5"/><line x1="19.25" x2="19.25" y1="6.5" y2="17.5"/><line x1="8.75" x2="15.25" y1="9" y2="9"/><line x1="12" x2="12" y1="9" y2="15.25"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:text-box" /></template>
