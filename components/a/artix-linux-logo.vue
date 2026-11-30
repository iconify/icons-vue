<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/itc_svbdr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="itc_svbdr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:artix-linux-logo" /></template>
