<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sr_7q-wzf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sr_7q-wzf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:devrant-logo-filled" /></template>
