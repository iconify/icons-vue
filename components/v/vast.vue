<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m9h7ohbwv.css';
import '../../css/j/j95_en9ym.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="m9h7ohbwv"/><path class="j95_en9ym"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:vast" /></template>
