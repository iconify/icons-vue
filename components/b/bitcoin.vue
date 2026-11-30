<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tl8561bkl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tl8561bkl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:bitcoin" /></template>
