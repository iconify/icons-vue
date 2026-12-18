<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/ul817u2au.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ul817u2au"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:soup" /></template>
