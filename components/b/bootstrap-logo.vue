<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fy-bkf5re.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fy-bkf5re"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:bootstrap-logo" /></template>
