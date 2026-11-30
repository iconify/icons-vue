<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fwu711-dg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fwu711-dg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:apache-doris-logo" /></template>
