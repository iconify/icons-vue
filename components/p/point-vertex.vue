<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c5e7w1bup.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c5e7w1bup"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="esoteric:point-vertex" /></template>
