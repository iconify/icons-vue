<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/ehyb29bua.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="ehyb29bua"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon-plain:crio-wordmark" /></template>
