<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lr7zz2fgi.css';
import '../../css/o/obbr50d7z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lr7zz2fgi"/><path class="obbr50d7z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:check-tick-square-broken-duo-solid" /></template>
