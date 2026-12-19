<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/siex35bjd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="primary siex35bjd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:decimal-decrease-duotone" /></template>
