<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ii8x97gfg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ii8x97gfg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:ice-cream-bowl" /></template>
