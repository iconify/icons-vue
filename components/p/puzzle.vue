<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kwhot-fmg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kwhot-fmg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:puzzle" /></template>
