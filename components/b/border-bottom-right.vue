<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pqc-y_nxr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pqc-y_nxr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:border-bottom-right" /></template>
