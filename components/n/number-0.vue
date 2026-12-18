<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tj8x_ebih.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tj8x_ebih"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:number-0" /></template>
