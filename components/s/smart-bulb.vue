<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wqss2v93b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wqss2v93b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:smart-bulb" /></template>
