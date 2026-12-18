<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/je7audb5p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="je7audb5p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:trumpet" /></template>
