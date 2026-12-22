<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dem--3bdf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dem--3bdf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:arrow-up-right" /></template>
