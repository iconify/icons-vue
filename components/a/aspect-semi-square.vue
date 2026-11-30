<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xduu25xfy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xduu25xfy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="esoteric:aspect-semi-square" /></template>
