<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/ezrl5gbfg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ezrl5gbfg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:headphones-2" /></template>
