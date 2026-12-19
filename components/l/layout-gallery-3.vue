<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lb2-6_b2y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lb2-6_b2y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:layout-gallery-3" /></template>
