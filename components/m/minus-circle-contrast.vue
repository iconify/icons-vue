<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/k2teu42yf.css';
import '../../css/n/ncjpk3f3i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="k2teu42yf"/><path class="ncjpk3f3i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:minus-circle-contrast" /></template>
