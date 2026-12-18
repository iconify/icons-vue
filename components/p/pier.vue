<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/u/uwi-usb7f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="3" x2="21" y1="9.5" y2="9.5"/><line x1="6" x2="6" y1="6.5" y2="16.5"/><line x1="12" x2="12" y1="6.5" y2="16.5"/><line x1="18" x2="18" y1="6.5" y2="16.5"/><path class="uwi-usb7f"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:pier" /></template>
