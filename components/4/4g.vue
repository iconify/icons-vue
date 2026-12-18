<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vcdszxbad.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vcdszxbad"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:4g" /></template>
