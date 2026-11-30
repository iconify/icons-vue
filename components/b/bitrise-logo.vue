<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hyn3wvbgg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hyn3wvbgg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:bitrise-logo" /></template>
