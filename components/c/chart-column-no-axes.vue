<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m0lvwxbrp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m0lvwxbrp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chart-column-no-axes" /></template>
