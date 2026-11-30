<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/drwza_b_g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="drwza_b_g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:autocannon-logo" /></template>
