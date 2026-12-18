<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p03qmlbjd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="p03qmlbjd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:security-guard" /></template>
