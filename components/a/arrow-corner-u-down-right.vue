<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cwu7jbbiq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cwu7jbbiq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:arrow-corner-u-down-right" /></template>
