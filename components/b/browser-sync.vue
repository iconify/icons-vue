<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/s/s6zxz0b-f.css';
import '../../css/w/w5t4udb6q.css';
import '../../css/p/p825deb8z.css';
import '../../css/f/f7z5x_bhc.css';
import '../../css/n/nxobwlaew.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="s6zxz0b-f"/><line x1="2.5" x2="21.5" y1="9.5" y2="9.5"/><circle class="w5t4udb6q"/><line x1="9.75" x2="18" y1="6.5" y2="6.5"/><path class="p825deb8z"/><path class="f7z5x_bhc"/><path class="nxobwlaew"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:browser-sync" /></template>
