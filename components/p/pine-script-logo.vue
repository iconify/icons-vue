<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gy-wu1bcd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gy-wu1bcd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:pine-script-logo" /></template>
