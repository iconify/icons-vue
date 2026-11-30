<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/upr39vbyt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="upr39vbyt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:open-collective-logo" /></template>
