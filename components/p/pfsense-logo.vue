<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sad7txbdq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sad7txbdq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:pfsense-logo" /></template>
