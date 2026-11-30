<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pxzdw8bfg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pxzdw8bfg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:red-hat-logo" /></template>
