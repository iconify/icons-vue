<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zi8drebio.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zi8drebio"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:ruff-logo" /></template>
