<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/k/kyf5vvbjd.css';
import '../../css/i/ic-z17z0g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="kyf5vvbjd"/><line x1="6" x2="18" y1="17.5" y2="17.5"/><path class="ic-z17z0g"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:distance" /></template>
