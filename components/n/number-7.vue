<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bj0u_x04b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bj0u_x04b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:number-7" /></template>
