<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/i180uo2ry.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="i180uo2ry"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:reka-ui-logo" /></template>
