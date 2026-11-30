<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uo2y2xb5h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uo2y2xb5h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="esoteric:point-chiron" /></template>
