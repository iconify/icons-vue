<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uyzwskz7w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uyzwskz7w"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:number-2" /></template>
