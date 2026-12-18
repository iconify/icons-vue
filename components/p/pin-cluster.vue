<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wza_ru00o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wza_ru00o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:pin-cluster" /></template>
