<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f6_7g4rdz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f6_7g4rdz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:umbraco-logo-filled" /></template>
