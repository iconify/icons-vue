<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/leip0abca.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="leip0abca"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:pino-logo" /></template>
