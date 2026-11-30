<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lns__y3gw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lns__y3gw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:cross" /></template>
