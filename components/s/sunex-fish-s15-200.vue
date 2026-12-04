<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/doylmfbyg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="doylmfbyg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="cbi:sunex-fish-s15-200" /></template>
