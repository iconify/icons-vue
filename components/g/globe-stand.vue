<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/h/hyb473bzd.css';
import '../../css/v/vacz-sn7b.css';
import '../../css/u/uq5vmto1l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="hyb473bzd"/><line x1="6.48" x2="17.52" y1="11.84" y2="7.16"/><path class="vacz-sn7b"/><path class="uq5vmto1l"/><line x1="12" x2="12" y1="17.75" y2="20.5"/><line x1="8" x2="16" y1="20.5" y2="20.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:globe-stand" /></template>
