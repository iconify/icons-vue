<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zyu6w9bmv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zyu6w9bmv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:cube-glass" /></template>
