<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/oplzbj7wg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="oplzbj7wg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="esoteric:trigram-mountain" /></template>
