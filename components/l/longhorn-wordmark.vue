<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gh726lfig.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="gh726lfig"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon-plain:longhorn-wordmark" /></template>
