<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/riv4ovbzr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="riv4ovbzr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:webstorm-logo" /></template>
