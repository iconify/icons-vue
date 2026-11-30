<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nzlxhcd8g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nzlxhcd8g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:rocky-linux-logo-filled" /></template>
