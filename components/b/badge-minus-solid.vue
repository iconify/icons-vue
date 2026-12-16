<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/klajkczyv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="klajkczyv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:badge-minus-solid" /></template>
