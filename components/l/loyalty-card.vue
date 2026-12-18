<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/s/sfuyqj3rc.css';
import '../../css/c/c4168mb1g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="sfuyqj3rc"/><path class="c4168mb1g"/><line x1="14.5" x2="18.5" y1="10.25" y2="10.25"/><line x1="14.5" x2="17" y1="13.75" y2="13.75"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:loyalty-card" /></template>
