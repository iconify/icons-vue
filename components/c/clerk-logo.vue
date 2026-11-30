<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cpc0wnblm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cpc0wnblm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:clerk-logo" /></template>
