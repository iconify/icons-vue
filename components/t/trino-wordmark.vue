<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/narlwebec.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="narlwebec"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon-plain:trino-wordmark" /></template>
