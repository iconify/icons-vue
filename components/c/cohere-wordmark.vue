<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vetm2ybum.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="vetm2ybum"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon-plain:cohere-wordmark" /></template>
