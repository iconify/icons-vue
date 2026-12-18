<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/f/fjpy42oer.css';
import '../../css/g/gehcqdxwu.css';
import '../../css/k/k4wspabnl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="fjpy42oer"/><path class="gehcqdxwu"/><rect class="k4wspabnl"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:sandwich" /></template>
