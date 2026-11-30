<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hfxcfebtc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hfxcfebtc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:chevron-up" /></template>
