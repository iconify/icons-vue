<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cwmr7ib2s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cwmr7ib2s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="esoteric:asteroid-vesta" /></template>
