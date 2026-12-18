<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/m4b0kn9nm.css';
import '../../css/a/aqhok2bbj.css';
import '../../css/k/k5cuun4bu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="m4b0kn9nm"/><circle class="aqhok2bbj"/><circle class="k5cuun4bu"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:focus" /></template>
