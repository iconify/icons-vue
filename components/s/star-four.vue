<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fk8uaob-w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fk8uaob-w"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:star-four" /></template>
