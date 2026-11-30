<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/o2fbw91lj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="o2fbw91lj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:zap" /></template>
