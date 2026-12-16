<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sa3mif6xz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sa3mif6xz wm-k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:dolphin-solid" /></template>
