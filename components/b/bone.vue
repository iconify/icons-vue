<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/so4hxobzy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="so4hxobzy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:bone" /></template>
