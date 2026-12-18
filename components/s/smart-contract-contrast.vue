<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/o8lji-b6x.css';
import '../../css/c/ce_xqmfrz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="o8lji-b6x"/><path class="ce_xqmfrz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:smart-contract-contrast" /></template>
