<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nue_lrb1h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nue_lrb1h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:caddy-logo" /></template>
