<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r2y38ebeb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="r2y38ebeb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:phone-pause" /></template>
