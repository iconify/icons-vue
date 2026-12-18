<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/t/t-7lz5bmz.css';
import '../../css/n/ngroj5bzb.css';
import '../../css/y/yphewc7qd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="t-7lz5bmz"/><circle class="ngroj5bzb"/><line x1="13.5" x2="20.5" y1="6.5" y2="6.5"/><circle class="yphewc7qd"/><line x1="13.5" x2="18.5" y1="17.5" y2="17.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:radio-button" /></template>
