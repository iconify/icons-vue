<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/epaju5bbr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="epaju5bbr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:list-start-solid" /></template>
