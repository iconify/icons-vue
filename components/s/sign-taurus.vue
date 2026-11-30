<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/q3kuoz9yg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="q3kuoz9yg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="esoteric:sign-taurus" /></template>
