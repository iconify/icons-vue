<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g5_szbbzo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g5_szbbzo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:text-outline" /></template>
