<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zja_6bc6y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zja_6bc6y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:chevron-right" /></template>
