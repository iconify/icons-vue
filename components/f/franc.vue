<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/m/mrlnlqbyo.css';
import '../../css/z/z5ppn0vso.css';
import '../../css/t/t-ezw9csu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="mrlnlqbyo"/><path class="z5ppn0vso"/><path class="t-ezw9csu"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:franc" /></template>
