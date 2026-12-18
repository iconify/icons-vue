<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/s/skd4orbvd.css';
import '../../css/k/ko91n5eeh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="skd4orbvd"/><line x1="2.75" x2="21.25" y1="19.5" y2="19.5"/><line x1="18.5" x2="18.5" y1="15.5" y2="4"/><path class="ko91n5eeh"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:moonrise" /></template>
