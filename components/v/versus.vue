<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r_h4v0zuc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="r_h4v0zuc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:versus" /></template>
