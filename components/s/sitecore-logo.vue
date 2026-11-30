<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/owgisdbgl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="owgisdbgl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:sitecore-logo" /></template>
