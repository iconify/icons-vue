<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/oue895b_h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="oue895b_h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:cup" /></template>
