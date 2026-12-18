<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/j/jtzp7rbiy.css';
import '../../css/i/i1t46rt8z.css';
import '../../css/s/sgkgbql0n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="jtzp7rbiy"/><circle class="i1t46rt8z"/><circle class="sgkgbql0n"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:doorbell" /></template>
