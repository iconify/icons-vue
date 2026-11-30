<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hrk73lbvg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hrk73lbvg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:hostinger-logo" /></template>
