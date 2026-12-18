<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/aty5_keqt.css';
import '../../css/u/u7h1-leds.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="aty5_keqt"/><path class="u7h1-leds"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:chevron-big-left-contrast" /></template>
