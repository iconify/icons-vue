<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/chnh4o6vx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="chnh4o6vx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="esoteric:aspect-trine" /></template>
