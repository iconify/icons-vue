<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dn6kgfbxl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dn6kgfbxl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:pentagon-number-7-filled" /></template>
