<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/v/vhyw010zs.css';
import '../../css/p/piytpub4x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="3.5" x2="20.5" y1="6" y2="6"/><line x1="3.5" x2="8" y1="12" y2="12"/><rect class="vhyw010zs"/><rect class="piytpub4x"/><line x1="15.5" x2="20.5" y1="18" y2="18"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:redact" /></template>
