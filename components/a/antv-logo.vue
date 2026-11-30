<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kb6-be7pt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kb6-be7pt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:antv-logo" /></template>
