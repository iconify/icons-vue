<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tqhe4cc4e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tqhe4cc4e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:umbraco-logo" /></template>
