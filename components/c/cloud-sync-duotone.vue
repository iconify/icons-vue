<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/c/cq_wu4lgm.css';
import '../../css/g/g_v-u7sva.css';
import '../../css/f/fw276ebjc.css';
import '../../css/w/w7en90-wl.css';
import '../../css/k/knsj2rbxw.css';
import '../../css/h/hvb6_na4i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="cq_wu4lgm"/><path class="g_v-u7sva"/><path class="fw276ebjc"/><path class="w7en90-wl"/><path class="knsj2rbxw"/><path class="hvb6_na4i"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:cloud-sync-duotone" /></template>
