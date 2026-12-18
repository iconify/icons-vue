<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mgeg2jbbg.css';
import '../../css/s/s-k_dnbnz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mgeg2jbbg"/><path class="s-k_dnbnz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:volume-two-duo-stroke" /></template>
