<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kwa9qibje.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kwa9qibje primary"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:grok-duotone" /></template>
