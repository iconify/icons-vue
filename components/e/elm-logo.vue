<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m3-n67b7p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m3-n67b7p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:elm-logo" /></template>
