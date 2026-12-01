<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/k5wmb_bjj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="k5wmb_bjj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:file-excel-filled" /></template>
