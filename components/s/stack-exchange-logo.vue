<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/u929pacze.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="u929pacze"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:stack-exchange-logo" /></template>
