<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wrkz_abpu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wrkz_abpu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:sketch-logo" /></template>
