<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wb254gb1y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wb254gb1y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:vacuum-cleaner-filled" /></template>
