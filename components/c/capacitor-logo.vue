<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dmn9dabdo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dmn9dabdo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:capacitor-logo" /></template>
