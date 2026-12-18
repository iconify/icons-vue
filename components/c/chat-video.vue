<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/i/ifmfo8sqo.css';
import '../../css/g/gli-vsbcp.css';
import '../../css/e/eoeamqj-b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ifmfo8sqo"/><rect class="gli-vsbcp"/><path class="eoeamqj-b"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:chat-video" /></template>
