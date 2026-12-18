<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/a/aq84b1bss.css';
import '../../css/u/uyc__wbkt.css';
import '../../css/q/q4bv1xbiz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="aq84b1bss"/><circle class="uyc__wbkt"/><line x1="3" x2="15" y1="10.75" y2="10.75"/><line x1="15" x2="20" y1="13.5" y2="13.5"/><line x1="18" x2="18" y1="13.5" y2="18"/><circle class="q4bv1xbiz"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:trailer" /></template>
