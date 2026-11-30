<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m88-2ybsn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m88-2ybsn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:chevron-left" /></template>
