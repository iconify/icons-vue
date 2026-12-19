<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/o29eu_f-k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="o29eu_f-k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:rectangle-image-arrow-up" /></template>
