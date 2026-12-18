<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v2rcwot4f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="v2rcwot4f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon-plain:circle-wordmark" /></template>
