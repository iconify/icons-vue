<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uy6cncu5z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uy6cncu5z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:uikit-navigation" /></template>
