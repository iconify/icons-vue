<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xf9rryb_k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xf9rryb_k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:desk-2" /></template>
