<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/a/az-uvcbva.css';
import '../../css/y/ygvbsv--n.css';
import '../../css/k/kikpvr41r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="az-uvcbva"/><rect class="ygvbsv--n"/><path class="kikpvr41r"/><line x1="13.25" x2="13.75" y1="14.5" y2="14.5"/><line x1="15.75" x2="16.25" y1="14.5" y2="14.5"/><line x1="18.25" x2="18.75" y1="14.5" y2="14.5"/><line x1="13.25" x2="13.75" y1="12" y2="12"/><line x1="15.75" x2="16.25" y1="12" y2="12"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:film-roll" /></template>
