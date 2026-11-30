<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cju5a2b5r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cju5a2b5r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:json-web-tokens-logo" /></template>
