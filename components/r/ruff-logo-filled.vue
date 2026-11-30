<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qtaw_feqw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qtaw_feqw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:ruff-logo-filled" /></template>
