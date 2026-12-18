<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/y/y1b8qab0p.css';
import '../../css/h/havun4bca.css';
import '../../css/m/merju6bic.css';
import '../../css/l/l2eya5brj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="y1b8qab0p"/><circle class="havun4bca"/><circle class="merju6bic"/><line x1="10.5" x2="17.5" y1="15.75" y2="15.75"/><path class="l2eya5brj"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:cable-reel" /></template>
