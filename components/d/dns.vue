<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/h/hc-bmlvua.css';
import '../../css/i/ilnuejbcl.css';
import '../../css/l/lwelovb4z.css';
import '../../css/l/lpasphx1i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="hc-bmlvua"/><line x1="7.75" x2="16.25" y1="7.25" y2="7.25"/><path class="ilnuejbcl"/><line x1="12" x2="12" y1="11.5" y2="14.5"/><rect class="lwelovb4z"/><circle class="lpasphx1i"/><line x1="10" x2="17.5" y1="17.75" y2="17.75"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:dns" /></template>
