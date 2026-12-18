<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/h/hgi6rxzak.css';
import '../../css/b/bl5r9iq5m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="hgi6rxzak"/><line x1="14.5" x2="20" y1="9.5" y2="4"/><path class="bl5r9iq5m"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:phone-outgoing" /></template>
