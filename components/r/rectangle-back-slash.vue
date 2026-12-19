<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/oz6-4_bka.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="oz6-4_bka"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:rectangle-back-slash" /></template>
