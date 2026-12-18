<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/foejmpqkc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="foejmpqkc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:puzzle-cube" /></template>
