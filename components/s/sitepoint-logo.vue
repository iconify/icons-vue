<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uo95vd_0m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uo95vd_0m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:sitepoint-logo" /></template>
